# 15. Commerce: AI that shops and sells

"Can it buy things for me safely?" Agentic shopping puts money in an agent's hands. These patterns keep purchases bounded, visible and reversible, and help AI improve the buying experience for people.

| Pattern | What it is | Use when | Watch out | Sources |
| --- | --- | --- | --- | --- |
| ★ Agent payment approval | Approve each agent charge before money moves, with item, price, seller and expiry | Any agent that can pay | Approvals that show only a total | [PG](https://aiuxplayground.com/pattern/agent-payment-approval) |
| ★ Agent spending limit | A cap set in advance per charge, merchant, category or period | Delegated purchasing | Limits nobody sees until a purchase fails | [PG](https://aiuxplayground.com/pattern/agent-spending-limit) |
| Virtual card | A single-use card locked to one seller and a set amount, issued for the agent | Agentic checkout | Reusing broad cards for convenience | [PG](https://aiuxplayground.com/pattern/virtual-card) |
| Merchant of record | Shows who sells, who handles returns, and which stores block agents | Agents buying across stores | Hiding that a marketplace seller is not the brand | [PG](https://aiuxplayground.com/pattern/merchant-of-record) |
| Purchase activity log | What the agent bought, is waiting to buy, and what shipped | Ongoing delegated buying | Logs without cancel or return actions | [PG](https://aiuxplayground.com/pattern/activity-log) |
| Universal cart | One cart across several merchants when AI shops for you | Comparison and bundle shopping | Mixed delivery and return terms hidden | [PG](https://aiuxplayground.com/pattern/universal-cart) |
| Instant buy | Buy inside the AI conversation without leaving for checkout | Repeat or low-risk purchases | One-tap buys on high-value items | [PG](https://aiuxplayground.com/pattern/instant-buy) |
| Personalised checkout | Checkout adapted to how this person usually pays and ships | Returning customers | Pre-selecting options people didn't choose | [PG](https://aiuxplayground.com/pattern/personalized-checkout) |
| Smart comparison | Builds a comparison table of options on request | Considered purchases | Comparisons tilted to the house brand | [PG](https://aiuxplayground.com/pattern/comparison) |
| Smart recommendations | Context-aware product suggestions with a reason | Catalogues | "Because you viewed" with no real reason | [PG](https://aiuxplayground.com/pattern/smart-recommendations) |
| Smart bundles | Complementary products offered together | Accessories and kits | Bundles that cost more than items alone | [PG](https://aiuxplayground.com/pattern/smart-bundles) |
| Visual search | Find products from a photo | Fashion, home, parts | Matches with no confidence shown | [PG](https://aiuxplayground.com/pattern/visual-search) |
| Semantic search | Search by meaning, not keywords | Large catalogues and content | Results with no explanation of the match | [PG](https://aiuxplayground.com/pattern/semantic-search) |
| Price drop alerts | Notifies people when a watched price falls | Considered purchases | Alert spam | [PG](https://aiuxplayground.com/pattern/price-drop-alerts) |
| Dynamic pricing | Prices adjusted by AI to demand | Travel, delivery, events | Unexplained surges that destroy trust; show the reason | [PG](https://aiuxplayground.com/pattern/dynamic-pricing) |
| Inventory prediction | Predicts stock needs from trends | Merchant tools | Predictions without the data behind them | [PG](https://aiuxplayground.com/pattern/inventory-prediction) |
| Return prediction | Predicts return likelihood and suggests fixes to the listing | Merchant tools | Blaming customers instead of the listing | [PG](https://aiuxplayground.com/pattern/return-prediction) |
| AI customer support | Proactive order help inside the shopping flow, with a human option | Post-purchase | No route to a person | [PG](https://aiuxplayground.com/pattern/ai-customer-support) |
| Fraud alert | Asks for verification on suspicious activity | Payments | False alarms with no fast path through | [PG](https://aiuxplayground.com/pattern/fraud-detection) |

**Sector example.** A D2C grocery brand's reorder agent restocks staples automatically under a weekly ₹3,000 limit using a virtual card, asks before adding anything new, and shows a weekly activity log with one-tap returns.
