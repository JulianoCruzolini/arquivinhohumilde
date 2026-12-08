# Exemplo em Python (FastAPI)

```python
import json
import logging
import os
import random
import time
import uuid
from contextvars import ContextVar
from datetime import datetime, timezone

from fastapi import FastAPI, Request

logger = logging.getLogger("wide_events")
_event: ContextVar[dict] = ContextVar("wide_event")

SLOW_MS = int(os.getenv("LOG_SLOW_MS", "2000"))
BASE_RATE = float(os.getenv("LOG_BASE_SAMPLE_RATE", "0.05"))


def current_event() -> dict:
    """Use nos handlers para enriquecer o evento da requisição atual."""
    return _event.get()


def sample(e: dict) -> tuple[bool, float]:
    always = (
        e.get("status_code", 0) >= 500
        or "error" in e
        or e.get("duration_ms", 0) > SLOW_MS
        or e.get("user", {}).get("subscription") == "enterprise"
    )
    if always:
        return True, 1.0
    return random.random() < BASE_RATE, BASE_RATE


app = FastAPI()


@app.middleware("http")
async def wide_event_middleware(request: Request, call_next):
    start = time.perf_counter()
    event = {
        "timestamp": datetime.now(timezone.utc).isoformat(),
        "request_id": request.headers.get("x-request-id") or str(uuid.uuid4()),
        "method": request.method,
        "path": request.url.path,  # trocar pela rota template se disponível
        "service": os.getenv("SERVICE_NAME"),
        "version": os.getenv("SERVICE_VERSION"),
        "deployment_id": os.getenv("DEPLOYMENT_ID"),
        "region": os.getenv("REGION"),
    }
    token = _event.set(event)
    try:
        response = await call_next(request)
        event["status_code"] = response.status_code
        event["outcome"] = "error" if "error" in event or response.status_code >= 400 else "success"
        return response
    except Exception as exc:
        event["status_code"] = 500
        event["outcome"] = "error"
        event.setdefault("error", {
            "type": type(exc).__name__,
            "message": str(exc),
            "retriable": getattr(exc, "retriable", False),
        })
        raise
    finally:
        event["duration_ms"] = round((time.perf_counter() - start) * 1000)
        keep, rate = sample(event)
        if keep:
            logger.info(json.dumps({**event, "sample_rate": rate}, default=str))
        _event.reset(token)


@app.post("/checkout")
async def checkout(request: Request):
    e = current_event()
    user = await get_user(request)
    e["user"] = {"id": user.id, "subscription": user.plan}
    cart = await get_cart(user.id)
    e["cart"] = {"id": cart.id, "item_count": len(cart.items), "total_cents": cart.total_cents}
    # ... chamada de pagamento, preenchendo e["payment"] e, em falha, e["error"]
    return {"ok": True}
```
