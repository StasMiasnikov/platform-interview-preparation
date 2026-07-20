# Distributed Systems

Apply the five prompts in [the shared framework](00-question-framework.md) to each scenario below (50 questions total).

1. Design a globally available customer-profile service with a strict regional data-residency requirement.
2. Reconcile inventory between an e-commerce checkout flow and eventually consistent warehouse systems.
3. Migrate a high-write relational monolith to a service-oriented architecture without a big-bang cutover.
4. Build an idempotent event-processing pipeline that must tolerate duplicate, delayed, and out-of-order events.
5. Choose a consistency model for financial ledger balances and explain the user-visible consequences.
6. Design multi-region failover for an API whose write path cannot accept split-brain data loss.
7. Operate a distributed cache when stale reads can cause both revenue loss and cascading origin overload.
8. Create a rate-limiting and fairness strategy for a multi-tenant API platform.
9. Evolve a public event schema across hundreds of producers and consumers with independent release schedules.
10. Diagnose and prevent retry storms during a partial dependency outage.

## Research-informed enrichment

11. Choose a durability and replay strategy for an event backbone that feeds both operational actions and regulated reporting.
12. Design a saga for a customer workflow that crosses payments, fulfillment, fraud, and partner services without distributed transactions.
13. Handle a schema rollback after consumers have started persisting a newly introduced event field.
14. Establish overload protection for a dependency whose latency degrades gradually before it fails.
15. Design a token, lease, or fencing strategy to prevent duplicate work during leader failover.
16. Decide where to place data ownership boundaries when a shared customer record has competing product uses.
17. Rebuild a search index from authoritative data without exposing partial or inconsistent results.
18. Design an asynchronous workflow where an external partner has no idempotency support and can be unavailable for days.
19. Explain how clock skew, time zones, and late data affect ordering, expiry, and audit claims in a distributed system.
20. Establish load-shedding priorities when a system must preserve paid transactions while degrading less critical features.
