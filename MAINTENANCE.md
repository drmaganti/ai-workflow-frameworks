# Maintenance and Freshness

AI tooling changes quickly. This repository should distinguish durable engineering principles from framework/product details that may become stale.

## Freshness categories

### Durable

Examples:

- use the simplest architecture that satisfies the requirement;
- keep deterministic validation around probabilistic outputs;
- evaluate agent/tool behavior with task-level outcomes;
- make failure/retry/termination behavior explicit.

Review when new evidence materially challenges the principle.

### Fast-changing

Examples:

- framework features and APIs;
- model/tool-calling capabilities;
- hosted-platform limits/pricing;
- provider-specific implementation guidance.

Review when major releases occur and during periodic maintenance.

## Review cadence

### Quarterly

- check external links;
- review framework/provider statements for staleness;
- update comparisons where major capabilities changed;
- remove obsolete recommendations;
- verify `INDEX.md` reflects the current document set.

### Event-driven

Review relevant sections after:

- a major framework release;
- a breaking API/model-platform change;
- new evaluation evidence that changes a recommendation;
- repeated implementation experience exposing a missing failure mode.

## Source-of-truth rule

Avoid repeating detailed framework facts in several documents. Keep one primary discussion and link to it elsewhere.

For time-sensitive claims, prefer language that makes the verification boundary clear, e.g. “As of <date>…” or “Verify current provider documentation before implementation.”

## Recommendation changes

When changing a recommendation materially, preserve the reasoning:

- what changed;
- what evidence triggered the change;
- which use cases are affected;
- whether the old guidance is still valid under narrower conditions.

This keeps the repository useful as an engineering decision record rather than a collection of rewritten opinions.

## Deprecation

Delete or archive material when it is no longer useful. Do not leave obsolete framework guidance appearing current merely to preserve document count.

## Quality principle

The repository should get **smaller and clearer** when the industry converges on simpler answers. Completeness is less valuable than accurate decision guidance.
