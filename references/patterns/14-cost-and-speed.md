# 14. Cost and speed: performance, budgets and limits

"How long, how much, and what's my limit?" AI work costs real time and money per request. These patterns make that visible and controllable before it surprises anyone.

| Pattern | What it is | Use when | Watch out | Sources |
| --- | --- | --- | --- | --- |
| ★ Cost estimates (Pre-task cost estimate) | Forecasts tokens, money and time before a run | Expensive or long runs | Estimates that are always wrong; show a range | SoA Cost estimates, [PG](https://aiuxplayground.com/pattern/pre-task-cost-estimate) |
| Cost transparency | Shows the price of an operation as it runs or right after | Usage-billed products | Anxiety-inducing meters on cheap actions | [PG](https://aiuxplayground.com/pattern/cost-transparency) |
| Running meters | Live token, cost and quota counters during execution | Power users and developers | Meters that distract from the work | [PG](https://aiuxplayground.com/pattern/running-meters) |
| ★ Hard budget ceilings | Enforced spend caps across runs and sessions | Agents with open-ended loops | Caps that stop mid-change without a safe state | [PG](https://aiuxplayground.com/pattern/hard-budget-ceilings) |
| Generation tokens (credits) | A visible allowance of generations to spend | Credit-based pricing | Credits that expire unexpectedly | AIP Generation Tokens |
| Rate limit warnings | Warns before a limit is reached and when it resets | Free tiers and shared quotas | Warnings only after the block | [PG](https://aiuxplayground.com/pattern/rate-limit-warnings) |
| Processing time estimates | Tells people how long a task will take | Anything over about ten seconds | Precise estimates that slip | [PG](https://aiuxplayground.com/pattern/processing-time-estimates) |
| Caching indicators | Shows when a result came from cache | Data and search products | Stale cached answers presented as fresh | [PG](https://aiuxplayground.com/pattern/caching-indicators) |
| Batch processing queue | Queues many requests with per-item progress | Bulk generation and analysis | A queue with no priority control | [PG](https://aiuxplayground.com/pattern/batch-processing-queue) |
| Resource usage dashboard | Shows compute, tokens and quota over time | Teams managing AI spend | Dashboards nobody owns | [PG](https://aiuxplayground.com/pattern/resource-usage-dashboard) |
| Performance tips | Suggests ways to make runs faster or cheaper | Heavy users | Tips that reduce quality silently | [PG](https://aiuxplayground.com/pattern/performance-optimization-tips) |

**Sector example.** A media company's video-generation tool shows "About 4 minutes, 12 credits" before each render, offers a free low-resolution draft first, and stops at the team's monthly cap with a clear request-more button.
