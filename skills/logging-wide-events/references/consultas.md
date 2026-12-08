# Consultas que o padrão habilita

Com um evento por requisição, perguntas de incidente viram consultas. Exemplos (SQL genérico; adapte ao backend — ClickHouse, BigQuery, Honeycomb, Datadog, Loki etc.):

**Falhas de checkout de clientes premium no fluxo novo, por código de erro**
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

**Regressão de latência por deploy**
```sql
SELECT version, deployment_id, quantile(0.99)(duration_ms) AS p99
FROM events
WHERE service = 'checkout-service' AND timestamp > now() - INTERVAL 1 DAY
GROUP BY version, deployment_id
ORDER BY p99 DESC;
```

**Taxa de erro por provedor de pagamento e região**
```sql
SELECT payment.provider, region,
       countIf(outcome = 'error') / count() AS taxa_erro
FROM events
WHERE payment.provider IS NOT NULL
GROUP BY payment.provider, region;
```

**Tudo que aconteceu com um cliente que reclamou**
```sql
SELECT * FROM events WHERE user.id = 'user_456' ORDER BY timestamp DESC LIMIT 50;
```

Ao contar volume com sampling ativo, pondere por `1 / sample_rate`.

## Mitos a desfazer com o usuário

- Structured logging ≠ wide events: estruturar é só o pré-requisito.
- Usar OTel não garante bom logging: falta o contexto de negócio.
- Wide events não substituem tracing: são complementares; o ideal é o span raiz ser o wide event.
- A separação "log para debug, métrica para dashboard" é artificial: métricas podem ser agregações sobre os eventos.
- Alta cardinalidade só é cara em backends legados; bancos colunares lidam bem com ela.
