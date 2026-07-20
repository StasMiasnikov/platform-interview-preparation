# Observability and Data

Apply the five prompts in [the shared framework](00-question-framework.md) to each scenario below (50 questions total).

1. Design observability for a distributed customer journey spanning browser, API, queues, and third parties.
2. Create telemetry standards that enable correlation without making service teams unable to ship.
3. Control exploding metric cardinality and log cost while preserving useful debugging evidence.
4. Redesign alerting for a service where symptoms precede infrastructure signals and pages are routinely ignored.
5. Choose what to trace, sample, retain, and redact for high-volume sensitive workloads.
6. Investigate an intermittent latency regression that does not correlate with CPU, memory, or error rate.
7. Establish data-quality SLOs for a pipeline feeding executive reports and automated decisions.
8. Build a self-service diagnostic experience for product teams without exposing sensitive tenant data.
9. Migrate observability vendors while preserving dashboards, historical context, and incident workflows.
10. Explain an operational narrative to executives using incomplete and conflicting telemetry.

## Research-informed enrichment

11. Establish semantic conventions across telemetry emitted by many languages, frameworks, and acquired systems.
12. Design a privacy-preserving correlation strategy for traces, logs, and user journeys.
13. Create a telemetry contract for a platform capability so service teams can diagnose it without direct infrastructure access.
14. Choose alerting and ownership boundaries for a shared dependency whose failures affect many products differently.
15. Diagnose a high-cardinality incident where the monitoring backend itself becomes unreliable.
16. Design a data-lineage and reproducibility model for an ML feature pipeline used in production decisions.
17. Decide which telemetry must be immutable or audit-grade and which can be sampled or discarded.
18. Build actionable observability for batch workflows whose failure is defined by freshness and correctness, not HTTP errors.
19. Use profiling, tracing, metrics, and logs together to investigate a CPU-cost regression.
20. Establish access controls and break-glass procedures for observability systems containing sensitive data.

## Research anchors

- [OpenTelemetry semantic conventions](https://opentelemetry.io/docs/specs/semconv/)
