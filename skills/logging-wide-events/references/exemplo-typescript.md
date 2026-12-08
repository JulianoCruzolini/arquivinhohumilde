# Exemplo em TypeScript (Hono/Express)

## Evento resultante (exemplo)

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
  "status_code": 402,
  "outcome": "error",
  "duration_ms": 1840,
  "sample_rate": 1,
  "user": { "id": "user_456", "subscription": "premium", "account_age_days": 412, "lifetime_value_cents": 98000 },
  "cart": { "id": "cart_991", "item_count": 3, "total_cents": 15999, "coupon_applied": "WINTER10" },
  "payment": { "method": "card", "provider": "stripe", "latency_ms": 1210, "attempt": 3 },
  "error": { "type": "PaymentError", "code": "card_declined", "message": "Card declined by issuer", "retriable": false, "stripe_decline_code": "insufficient_funds" },
  "feature_flags": { "new_checkout_flow": true, "express_payment": false }
}
```

## Middleware

```ts
import { randomUUID } from "crypto";

export type WideEvent = Record<string, any>;

export async function wideEventMiddleware(ctx: any, next: () => Promise<void>) {
  const start = Date.now();
  const event: WideEvent = {
    timestamp: new Date(start).toISOString(),
    request_id: ctx.req.header("x-request-id") ?? randomUUID(),
    method: ctx.req.method,
    path: ctx.req.routePath ?? ctx.req.path, // preferir a rota template
    service: process.env.SERVICE_NAME,
    version: process.env.SERVICE_VERSION,
    deployment_id: process.env.DEPLOYMENT_ID,
    region: process.env.REGION,
  };
  ctx.set("wideEvent", event);

  try {
    await next();
    event.status_code = ctx.res.status;
    event.outcome = event.error || ctx.res.status >= 400 ? "error" : "success";
  } catch (err: any) {
    event.status_code = 500;
    event.outcome = "error";
    event.error ??= {
      type: err?.name ?? "Error",
      code: err?.code,
      message: err?.message,
      retriable: err?.retriable ?? false,
    };
    throw err;
  } finally {
    event.duration_ms = Date.now() - start;
    const { keep, rate } = sample(event);
    if (keep) logger.info({ ...event, sample_rate: rate }); // emissão única
  }
}
```

## Handler enriquecendo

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
  event.feature_flags = await flags.evaluate(user, ["new_checkout_flow", "express_payment"]);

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

## Tail sampling

```ts
const SLOW_MS = Number(process.env.LOG_SLOW_MS ?? 2000); // idealmente o p99 do serviço
const BASE_RATE = Number(process.env.LOG_BASE_SAMPLE_RATE ?? 0.05);

export function sample(e: WideEvent): { keep: boolean; rate: number } {
  const always =
    (e.status_code ?? 0) >= 500 ||
    Boolean(e.error) ||
    (e.duration_ms ?? 0) > SLOW_MS ||
    e.user?.subscription === "enterprise" ||
    Boolean(e.feature_flags?.new_checkout_flow);
  if (always) return { keep: true, rate: 1 };
  return { keep: Math.random() < BASE_RATE, rate: BASE_RATE };
}
```
