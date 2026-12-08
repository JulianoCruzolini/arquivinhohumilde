# Logging com Wide Events — guia de referência

> Resumo e adaptação, em palavras próprias, das ideias do ensaio **"Logging sucks"** de Boris Tane.
> Original: https://loggingsucks.com/ (o texto original não é reproduzido aqui; os exemplos de código foram reescritos).
> Objetivo deste arquivo: servir de contexto/instrução para um agente que vai implementar ou revisar logging em um sistema.

---

## 1. Tese central

Logs tradicionais não "mentem" de propósito: eles simplesmente **não foram desenhados para responder perguntas** sobre sistemas distribuídos. Fazer `grep` em linhas soltas durante um incidente é lento e frágil, e **adotar OpenTelemetry sozinho não resolve isso**.

A mudança proposta: em vez de registrar *o que o código está fazendo* (passo a passo), registrar **o que aconteceu com cada requisição**, em **um único evento rico em contexto** por requisição, por serviço.

---

## 2. Por que o modelo atual falha

- O padrão de logging nasceu na era dos monólitos. Hoje uma única requisição pode atravessar ~15 serviços, vários bancos, caches e filas.
- Uma requisição bem-sucedida comum gera dezenas de linhas de log espalhadas (startup, pool de conexão, auth/JWT, query lenta, retry, circuit breaker, health check, upload, warnings de API depreciada…).
- Em escala (ex.: ~10 mil usuários simultâneos), isso vira **centenas de milhares de linhas por segundo**, quase todas inúteis isoladamente.

### Busca por string é quebrada

- O mesmo identificador aparece em formatos diferentes em cada lugar: `user-123`, `user_id=user-123`, `{"userId":"user-123"}`, `[user:user-123]`, texto livre…
- Serviços a jusante muitas vezes não logam o `user_id`, só o `order_id` — você precisa encadear várias buscas manualmente.
- **Logs são otimizados para escrita, não para consulta.**

---

## 3. Vocabulário

| Termo | Significado |
|---|---|
| **Structured logging** | Logs em pares chave/valor ou JSON. É **pré-requisito**, mas não basta. |
| **Cardinalidade** | Quantidade de valores distintos que um campo pode ter. `user_id`, `request_id` = alta; `http_method`, `region` = baixa. |
| **Dimensionalidade** | Quantidade de campos em um evento. Wide events têm alta dimensionalidade. |
| **Wide event** | Um evento por requisição por serviço, com muitos campos (dezenas, idealmente 50+) de contexto técnico **e de negócio**. |
| **Canonical log line** | Mesmo conceito, nome popularizado pela Stripe: uma linha "canônica" por requisição que resume tudo. |

**Campos de alta cardinalidade são justamente os mais úteis para debugar** (qual usuário, qual pedido, qual carrinho). Não os evite.

---

## 4. OpenTelemetry não resolve sozinho

OTel é um **protocolo + SDKs** para coletar e exportar telemetria (logs, métricas, traces). Ótimo para não ficar preso a fornecedor.

Mas OTel **não**:
- decide o que vale a pena registrar;
- adiciona contexto de negócio (plano do usuário, valor do carrinho, feature flags);
- muda o modelo mental de "log de passos" para "evento por requisição".

Ou seja: é encanamento. O conteúdo continua sendo responsabilidade sua.

---

## 5. A solução: wide events / canonical log lines

### Formato de exemplo

Um evento emitido ao final de uma requisição de checkout:

```json
{
  "timestamp": "2026-01-15T14:32:07.412Z",
  "request_id": "req_8f2a91",
  "trace_id": "4bf92f3577b34da6",
  "service": "checkout-service",
  "version": "2.14.0",
  "deployment_id": "dep_7781",
  "region": "us-east-1",
  "method": "POST",
  "path": "/checkout",
  "status_code": 500,
  "duration_ms": 1840,
  "outcome": "error",

  "user": {
    "id": "user_456",
    "subscription": "premium",
    "account_age_days": 412,
    "lifetime_value_cents": 98000
  },
  "cart": {
    "id": "cart_991",
    "item_count": 3,
    "total_cents": 15999,
    "coupon_applied": "WINTER10"
  },
  "payment": {
    "method": "card",
    "provider": "stripe",
    "latency_ms": 1210,
    "attempt": 3
  },
  "error": {
    "type": "PaymentError",
    "code": "card_declined",
    "message": "Card declined by issuer",
    "retriable": false,
    "stripe_decline_code": "insufficient_funds"
  },
  "feature_flags": {
    "new_checkout_flow": true,
    "express_payment": false
  }
}
```

Grupos de campos recomendados:
- **Infra/requisição:** `timestamp`, `request_id`, `trace_id`, `service`, `version`, `deployment_id`, `region`, `method`, `path`, `status_code`, `duration_ms`, `outcome`
- **Usuário:** `id`, `subscription`, `account_age_days`, `lifetime_value_cents`
- **Domínio (ex.: carrinho, pagamento):** ids, quantidades, valores, provedor, latência, nº da tentativa
- **Erro:** `type`, `code`, `message`, `retriable`, + códigos específicos do provedor
- **Feature flags** ativas na requisição

### Por que isso é poderoso

Um cliente reclama que "o checkout falhou". Com **um único evento** você responde na hora: usuário premium, falhou na 3ª tentativa de pagamento, saldo insuficiente, e estava no fluxo novo de checkout. Sem cruzar 15 serviços com grep.

---

## 6. Consultas que passam a ser possíveis

Debugar vira **analytics sobre dados estruturados**. Exemplos:

- Falhas de checkout de usuários premium na última hora, com `new_checkout_flow = true`, agrupadas por `error.code`.
- p99 de `duration_ms` por `version` / `deployment_id` (detectar regressão de deploy).
- Taxa de erro por `payment.provider` e `region`.
- Erros que afetam clientes de alto `lifetime_value_cents`.

```sql
SELECT error.code, count(*) AS falhas
FROM events
WHERE service = 'checkout-service'
  AND outcome = 'error'
  AND user.subscription = 'premium'
  AND feature_flags.new_checkout_flow = true
  AND timestamp > now() - INTERVAL 1 HOUR
GROUP BY error.code
ORDER BY falhas DESC;
```

---

## 7. Implementação

Padrão: **middleware cria o evento no início, handlers enriquecem durante a requisição, middleware emite uma única vez no final** (sempre, inclusive em erro).

### Middleware (TypeScript, estilo Hono/Express)

```ts
import { randomUUID } from "crypto";

type WideEvent = Record<string, unknown>;

export async function wideEventMiddleware(ctx: any, next: () => Promise<void>) {
  const start = Date.now();

  const event: WideEvent = {
    request_id: ctx.req.header("x-request-id") ?? randomUUID(),
    timestamp: new Date(start).toISOString(),
    method: ctx.req.method,
    path: ctx.req.path,
    service: process.env.SERVICE_NAME,
    version: process.env.SERVICE_VERSION,
    deployment_id: process.env.DEPLOYMENT_ID,
    region: process.env.REGION,
  };

  // Disponibiliza o evento para os handlers enriquecerem
  ctx.set("wideEvent", event);

  try {
    await next();
    event.status_code = ctx.res.status;
    event.outcome = "success";
  } catch (err: any) {
    event.status_code = 500;
    event.outcome = "error";
    event.error = {
      type: err?.name ?? "Error",
      message: err?.message,
      code: err?.code,
      retriable: err?.retriable ?? false,
    };
    throw err;
  } finally {
    event.duration_ms = Date.now() - start;
    if (shouldSample(event)) {
      logger.info(event); // UMA emissão por requisição
    }
  }
}
```

### Handler enriquecendo o evento

```ts
app.post("/checkout", async (ctx) => {
  const event = ctx.get("wideEvent") as WideEvent;

  const user = await getUser(ctx);
  event.user = {
    id: user.id,
    subscription: user.plan,
    account_age_days: daysSince(user.createdAt),
    lifetime_value_cents: user.ltvCents,
  };

  const cart = await getCart(user.id);
  event.cart = {
    id: cart.id,
    item_count: cart.items.length,
    total_cents: cart.totalCents,
    coupon_applied: cart.coupon ?? null,
  };

  const t0 = Date.now();
  const result = await chargePayment(cart, user);
  event.payment = {
    method: result.method,
    provider: "stripe",
    latency_ms: Date.now() - t0,
    attempt: result.attempt,
  };

  if (!result.ok) {
    event.error = {
      type: "PaymentError",
      code: result.code,
      message: result.message,
      retriable: result.retriable,
      stripe_decline_code: result.declineCode,
    };
    return ctx.json({ error: "payment_failed" }, 402);
  }

  return ctx.json({ orderId: result.orderId });
});
```

Regras práticas:
- **Não** espalhe `logger.info("passo X")` pelo código; adicione campos ao evento.
- Inclua contexto de negócio, não só técnico.
- Use nomes de campos consistentes entre serviços (`user.id` sempre igual, em todo lugar).
- Propague `request_id`/`trace_id` entre serviços.

---

## 8. Sampling (controle de custo)

Guardar 100% dos eventos pode ficar caro. Mas **amostragem aleatória ingênua é perigosa**: pode descartar exatamente a requisição que explicava o incidente.

### Tail sampling

Decida **depois** que a requisição terminou, quando você já sabe como ela foi:

1. Manter **todos os erros**.
2. Manter **requisições lentas** (acima de um limiar / p99).
3. Manter **usuários/sessões específicos** (VIPs, enterprise, contas de teste, sessões marcadas, features em rollout).
4. Do resto, manter **uma fração aleatória** (ex.: 1–5%).

```ts
const SLOW_MS = 2000; // idealmente derivado do p99 real do serviço
const BASE_RATE = 0.05;

export function shouldSample(e: any): boolean {
  if ((e.status_code ?? 0) >= 500) return true;
  if (e.error) return true;
  if ((e.duration_ms ?? 0) > SLOW_MS) return true;
  if (e.user?.subscription === "enterprise") return true;
  if (e.feature_flags?.new_checkout_flow) return true;
  return Math.random() < BASE_RATE;
}
```

Dica: registre a taxa de amostragem no próprio evento (ex.: `sample_rate`) para poder reponderar contagens em consultas.

---

## 9. Mitos comuns

| Mito | Realidade |
|---|---|
| "Structured logging = wide events" | Estruturar é só o pré-requisito; o que importa é **um evento rico por requisição**. |
| "Uso OTel, então estou coberto" | OTel transporta dados; você ainda precisa decidir e adicionar o contexto de negócio. |
| "Wide events são só tracing" | São complementares. O ideal é que o span raiz do trace **seja** o wide event, enriquecido. |
| "Logs servem para debug, métricas para dashboard" | Essa divisão é artificial: com wide events, métricas são agregações sobre os eventos. |
| "Alta cardinalidade é cara demais" | Só em sistemas legados. Bancos colunares modernos (ex.: ClickHouse e similares) lidam bem com isso. |

---

## 10. Checklist para o agente

Ao implementar/revisar logging em um serviço:

- [ ] Existe um middleware que cria **um** evento por requisição e o emite no `finally`?
- [ ] O evento tem campos de infra: `request_id`, `trace_id`, `service`, `version`, `deployment_id`, `region`, `method`, `path`, `status_code`, `duration_ms`, `outcome`?
- [ ] Handlers adicionam contexto de **negócio** (usuário, plano, entidades do domínio, valores)?
- [ ] Erros entram no evento como objeto estruturado (`type`, `code`, `message`, `retriable`, códigos do provedor)?
- [ ] Feature flags ativas estão no evento?
- [ ] Nomes de campos são consistentes entre serviços?
- [ ] IDs de correlação são propagados entre serviços?
- [ ] Logs de "passo a passo" espalhados foram removidos ou convertidos em campos?
- [ ] Há tail sampling que preserva erros, lentidão e usuários importantes?
- [ ] O destino dos eventos suporta consultas com alta cardinalidade?
- [ ] Nada sensível (senhas, tokens, dados de cartão, PII desnecessária) vai para o evento?

---

## Referência

- Boris Tane — *Logging sucks* — https://loggingsucks.com/
