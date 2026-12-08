---
name: logging-wide-events
description: Use ao adicionar, revisar ou refatorar logging, observabilidade ou instrumentação de um serviço (APIs, workers, consumers de fila). Aplica o padrão de wide events / canonical log lines — um evento estruturado e rico em contexto por requisição, por serviço — com tail sampling.
---

# Logging com wide events

Baseado nas ideias de Boris Tane em https://loggingsucks.com/ (adaptado, não copiado).

## Princípio

Registre **o que aconteceu com cada requisição**, não o que o código está fazendo passo a passo.
Cada unidade de trabalho (requisição HTTP, mensagem de fila, job) gera **exatamente um evento estruturado**, emitido no final, contendo contexto técnico **e** de negócio. Debugar passa a ser consultar dados, não fazer `grep`.

Termos:
- **Wide event / canonical log line:** o evento único por requisição, com muitos campos (mire em dezenas).
- **Cardinalidade:** nº de valores distintos de um campo. Campos de alta cardinalidade (`user.id`, `order.id`) são os mais úteis — inclua-os.
- **Structured logging** (JSON/chave-valor) é pré-requisito, não a solução.
- **OpenTelemetry** é transporte. Não decide o que registrar nem adiciona contexto de negócio.

## Antes de mudar código

1. Identifique a stack, o framework web/worker e a biblioteca de log já usada. Reaproveite-a; não troque de biblioteca sem pedir.
2. Verifique se o projeto já usa OpenTelemetry ou tracing. Se sim, o wide event deve ser **o span raiz enriquecido com atributos** (ou um log emitido no fim do span raiz com o mesmo `trace_id`), não uma estrutura paralela.
3. Localize o ponto de entrada comum das requisições (middleware, interceptor, decorator, wrapper do consumer).
4. Liste os logs "passo a passo" existentes. **Não apague logs existentes sem confirmar com o usuário**; proponha convertê-los em campos do evento.

## Passos de implementação

1. **Criar o evento no início** (middleware/wrapper) com os campos de infra:
   `timestamp`, `request_id` (reaproveitar header recebido ou gerar), `trace_id`, `service`, `version`, `deployment_id`, `region`, `method`, `path` (rota template, ex. `/orders/:id`, não a URL crua).
2. **Disponibilizar o evento** para o resto da requisição (contexto do framework, `contextvars`, `AsyncLocalStorage`, request-scoped DI etc.).
3. **Enriquecer nos handlers** com contexto de negócio, agrupado por objeto:
   - `user`: `id`, plano/assinatura, idade da conta, valor do cliente
   - entidades do domínio (`cart`, `order`, `payment`…): ids, quantidades, valores, provedor externo, `latency_ms` de chamadas externas, nº da tentativa
   - `feature_flags`: flags avaliadas nesta requisição
4. **Registrar erros como objeto** no evento: `error.type`, `error.code`, `error.message`, `error.retriable` e códigos específicos do provedor (ex. `stripe_decline_code`).
5. **Finalizar sempre** (bloco `finally` ou equivalente, inclusive quando há exceção): `status_code`, `outcome` (`success`/`error`), `duration_ms`.
6. **Aplicar tail sampling** e emitir **uma única vez**.
7. **Propagar** `request_id`/`trace_id` nas chamadas a outros serviços e filas.

## Tail sampling

A decisão de guardar é tomada **depois** que a requisição terminou. Nunca use só amostragem aleatória.

Guardar sempre:
- `status_code >= 500` ou qualquer `error`
- requisições lentas (acima do p99 do serviço; se desconhecido, usar um limiar configurável)
- usuários/sessões importantes (enterprise/VIP, contas de teste, sessões marcadas)
- requisições com features em rollout

Do restante, guardar uma fração aleatória configurável (padrão 1–5%). Registre `sample_rate` no evento para reponderar contagens.

## Convenções

- Nomes de campos em `snake_case`, iguais em todos os serviços (`user.id` é sempre `user.id`).
- Valores monetários em centavos inteiros (`total_cents`), durações em ms (`duration_ms`).
- Objetos aninhados por domínio em vez de prefixos soltos.
- Configuração (limiar de lentidão, taxa base, nome do serviço, versão) vem de variáveis de ambiente.

## Nunca colocar no evento

Senhas, tokens, chaves de API, cookies de sessão, números de cartão, CVV, documentos (CPF, RG, passaporte), corpo bruto de requisição/resposta. PII só quando necessária e com o mínimo (prefira IDs a nomes/e-mails).

## Validação

- [ ] Uma requisição de sucesso gera exatamente **um** evento.
- [ ] Uma requisição que lança exceção também gera **um** evento, com `outcome: "error"` e `error` preenchido.
- [ ] O evento contém campos de infra, de negócio e feature flags.
- [ ] `duration_ms` e `status_code` estão corretos.
- [ ] Sampling mantém erros e lentidão e descarta parte do tráfego normal (teste unitário da função de sampling).
- [ ] Nenhum dado sensível aparece no evento.
- [ ] Testes existentes continuam passando.

Mostre ao usuário um exemplo real do evento gerado ao final.

## Referências

- `references/exemplo-typescript.md` — middleware, handler e sampling (Hono/Express).
- `references/exemplo-python.md` — mesma ideia em FastAPI.
- `references/consultas.md` — exemplos de perguntas/consultas que o padrão habilita.
