# Incident Simulations

Use disposable local environments only. Never inject failures into employer or shared production systems.

For each simulation record: user impact, timeline, detection, hypotheses, evidence, root/contributing causes, mitigation, recovery validation, follow-up actions and what monitoring would have shortened detection.

Suggested scenarios:
- CPU saturation
- Memory pressure / OOM kill
- Disk full and inode exhaustion
- DNS failure
- Expired TLS certificate
- Bad deployment / failed readiness probe
- Dependency latency and retry storm
- Kafka consumer lag
- Database connection pool exhaustion
- Metrics pipeline unavailable
