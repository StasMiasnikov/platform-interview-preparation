# Shared Question Framework

For every scenario in this library, answer all five prompts below. Together they are five independent interview questions.

1. **Design:** What would you build, and what assumptions, boundaries, and non-functional requirements drive the design?
2. **Trade-off:** Which credible alternative would you reject, and why? Address cost, latency, reliability, security, operability, and organizational impact.
3. **Failure:** What can fail, how would users experience it, and how would you detect, contain, and recover?
4. **Operating model:** Who owns the service or platform, what SLOs and controls apply, and how will lifecycle, capacity, and change be managed?
5. **Leadership:** How would you align stakeholders, sequence delivery, measure adoption or value, and handle disagreement?

## Principal / Architect scoring rubric

| Score | Signal |
|---:|---|
| 1 | Names tools or patterns without a coherent design, evidence, or ownership model. |
| 2 | Produces a workable local design but misses important trade-offs or cross-team effects. |
| 3 | Makes explicit trade-offs, designs for failure, defines measures, and gives a credible rollout. |
| 4 | Reframes the problem well, balances technical and organizational constraints, and establishes a durable operating model. |

Strong answers are specific enough to be testable but do not pretend there is one universal architecture.
