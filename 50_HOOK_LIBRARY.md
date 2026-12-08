# 50-Hook Library (Non-Generic, Evidence-First)

## Curiosity-Driven (1–5)
1. **Use when:** Sharing a counter-intuitive result. — *"We deleted 40% of our test suite and caught more bugs."*
2. **Use when:** Revealing an overlooked bottleneck. — *"The slowest part of our API wasn't the database. It was JSON serialization."*
3. **Use when:** Explaining a hidden system behavior. — *"Most engineers think LinkedIn uses WebSockets for chat. It actually uses SSE over HTTP/3."*
4. **Use when:** Auditing a tool/process. — *"I spent 6 hours reading our cloud bill. One line item accounted for 58% of the cost."*
5. **Use when:** Sharing a quiet failure. — *"Our deployment succeeded with 0 errors. Nobody could log in for 20 minutes."*

## Contrarian (6–10)
6. **Use when:** Challenging a popular best practice. — *"Microservices are usually an organizational workaround, not a technical requirement."*
7. **Use when:** Questioning a metric. — *"100% test coverage gave us false confidence and slowed every release."*
8. **Use when:** Pushing back on hype. — *"You don't need a vector database for 10,000 documents."*
9. **Use when:** Rethinking hiring. — *"Take-home assignments filter out senior engineers with families, not bad coders."*
10. **Use when:** Critiquing meetings. — *"Daily standups are status theater when your tickets are already updated."*

## Story-Driven (11–15)
11. **Use when:** Recounting a production incident. — *"At 2:14 AM, our primary replica ran out of disk space."*
12. **Use when:** Sharing a career pivot. — *"I turned down a 30% raise to join a 4-person team. Here's how I evaluated the risk."*
13. **Use when:** Describing a hard conversation. — *"My manager told me my code was too clever for the team."*
14. **Use when:** Explaining a product launch. — *"We spent 4 months building a feature 3 people used."*
15. **Use when:** Reflecting on mentorship. — *"The best code review I ever got was two sentences long."*

## Technical (16–20)
16. **Use when:** Explaining architecture. — *"How React Server Components and Server-Driven UI work together in production:"*
17. **Use when:** Comparing protocols. — *"Why Server-Sent Events beat WebSockets for unidirectional feeds:"*
18. **Use when:** Debugging performance. — *"A single missing index turned a 4ms query into a 12-second timeout."*
19. **Use when:** Discussing security. — *"Content Security Policy isn't enough if you ignore Trusted Types."*
20. **Use when:** Explaining caching. — *"Immutable asset hashing is the easiest 10x win in web performance."*

## Data-Driven (21–25)
21. **Use when:** Sharing benchmark results. — *"We benchmarked 3 JSON parsers on 100MB payloads. Here are the numbers:"*
22. **Use when:** Reporting user behavior. — *"56% of our post impressions came from outside our network. Here's why:"*
23. **Use when:** Analyzing bundle size. — *"Shipping 3.5 MB of JavaScript is normal at scale—if you code-split it into 62 chunks."*
24. **Use when:** Tracking A/B tests. — *"We ran 20 controlled posts over 30 days. External links didn't fail for the reason you think."*
25. **Use when:** Measuring latency. — *"HTTP/3 cut our tail latency by 18% on mobile networks."*

## Personal Experience (26–30)
26. **Use when:** Sharing a mistake. — *"I shipped a breaking schema change without a migration rollback."*
27. **Use when:** Discussing burnout. — *"Working 60-hour weeks didn't make me a 2x engineer. It made me sloppy."*
28. **Use when:** Reflecting on leadership. — *"The hardest part of becoming a tech lead is letting someone else write worse code."*
29. **Use when:** Learning a new domain. — *"I spent 30 days reverse-engineering a platform I thought I understood."*
30. **Use when:** Changing habits. — *"I stopped checking Slack before 10 AM. My deep-work output doubled."*

## Unexpected Lessons (31–35)
31. **Use when:** A simple fix beat a complex one. — *"A 12-line bash script replaced a $400/month SaaS tool."*
32. **Use when:** Customer feedback surprised you. — *"Users didn't want our AI assistant. They wanted a faster CSV export."*
33. **Use when:** Documentation mattered. — *"Our best onboarding tool wasn't a video. It was a 1-page architecture diagram."*
34. **Use when:** Simplicity won. — *"Boring technology is undefeated in production."*
35. **Use when:** Constraints helped. — *"Cutting our budget in half forced the best architectural decision we made all year."*

## Problem / Solution (36–40)
36. **Use when:** Solving flaky tests. — *"Flaky E2E tests were blocking every PR. Here's how we quarantined them:"*
37. **Use when:** Fixing slow builds. — *"Our CI pipeline took 28 minutes. Caching reduced it to 4."*
38. **Use when:** Handling rate limits. — *"If your third-party API returns 429s, exponential backoff isn't enough."*
39. **Use when:** Securing secrets. — *"Hardcoded API keys in CI logs are more common than you think. Fix it in 5 minutes:"*
40. **Use when:** Scaling queues. — *"When your background worker queue backs up, dead-letter queues save you."*

## Research Findings (41–45)
41. **Use when:** Summarizing a paper. — *"LinkedIn Engineering's LiRank paper explains why likes matter less than you think:"*
42. **Use when:** Explaining dwell time. — *"Platforms don't just count clicks. They measure how long a post stays in your viewport."*
43. **Use when:** Analyzing search. — *"Content search is the most underrated discovery surface on professional networks."*
44. **Use when:** Reviewing security headers. — *"I audited 10 major web apps' CSP headers. Only 2 enforced Trusted Types."*
45. **Use when:** Studying APIs. — *"Rest.li 2.0 + normalized JSON is still one of the cleanest ways to hydrate client stores."*

## Professional Opinions (46–50)
46. **Use when:** Discussing AI coding. — *"AI writes code fast. Senior engineers are now paid to review it skeptically."*
47. **Use when:** Commenting on resumes. — *"Your GitHub README matters more than your GPA."*
48. **Use when:** Discussing observability. — *"Logs without structured trace IDs are just expensive text files."*
49. **Use when:** Talking about product. — *"Engineers who talk to customers build better APIs."*
50. **Use when:** Framing career growth. — *"Writing clearly is the highest-leverage skill a software engineer can learn."*
