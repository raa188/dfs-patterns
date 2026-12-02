# DFS Template: Which of the 10 Patterns Fits Your Problem, How Do You Recognize It in Seconds, and Is AlgoMonster's Template System Worth Paying For?

A "DFS template" isn't one snippet worth memorizing. Depth-first search shows up in interviews as about ten distinct skeletons: tree traversal, grid flood fill, backtracking, bottom-up aggregation, plus six more, and the skill that actually gets offers is looking at a problem statement and knowing which one it's asking for. This article gives you all ten with their complexities, the signal-to-template recognition table that most front-page articles skip, the mistakes that genuinely fail submissions, and then a straight answer on AlgoMonster, a paid prep course built around roughly 48 templates of the same kind: Pro Yearly is $99 on its pricing page, there is no monthly plan, and there is no published refund policy, so read the billing section before you click buy.

> **Quick pick:** Start with AlgoMonster's free plan and see whether its template-first style clicks for you. If it does, Pro Yearly at $99 covers everything for a year. If you already name patterns instantly and only want volume on real questions, you don't need it. 👉 [Check the current plans and prices](https://algo.monster/special-offer?fpr=li69)

## The Ten DFS Templates, in One Table

Every template below runs on the same engine: a stack, either the implicit call stack of recursion or an explicit one. Graphs cost O(V + E) time and trees O(n), with O(h) space where h is the tree height, because the stack holds a single root-to-node path at a time. What separates the ten is what you do at each node, what you pass down, and what you return.

| Template | Use case | Key operation | Time | Space |
| --- | --- | --- | --- | --- |
| 1. Tree Traversal | Visit all nodes | Recursive or stack | O(n) | O(h) |
| 2. Graph / Grid DFS | Explore graph, flood fill | Visited set or in-place mark | O(V+E) | O(V) |
| 3. Path Finding | Find specific paths | Track path | O(n) | O(h) |
| 4. Backtracking | Try all paths | Undo choices | O(b^d) | O(d) |
| 5. Modification | Change structure | Update nodes | O(n) | O(h) |
| 6. Bottom-up | Aggregate info | Post-order return | O(n) | O(h) |
| 7. 2-Pass DFS | Boundary elimination | Two-phase flood | O(m×n) | O(m×n) |
| 8. Path Signature | Encode shapes | Directional tracking | O(m×n) | O(m×n) |
| 9. Grid DFS + Backtrack | One best path in a grid | Mark, recurse, restore | O(4^k) | O(k) |
| 10. Weighted Graph DFS | Ratio/division queries | Product accumulation | O(Q·(V+E)) | O(V+E) |

Templates 1 through 6 are tree-shaped, 7 through 10 extend to grids and weighted graphs. Most interview volume lives in 1, 2, 4, and 6, which is why those four appear in nearly every problem list on the topic.

## How to Pick the Right DFS Template in Seconds

Read the wording in the statement, check the constraint, then read the last column before you write a line. The constraint thresholds are not decoration: n ≤ 10 makes an n! enumeration acceptable (about 3.6 million states), while n ≤ 20 only tolerates a 2ⁿ search, so the number in the constraints often decides the template for you.

| Signal in the statement | Constraint cue | Reach for | Not this if |
| --- | --- | --- | --- |
| "inorder / preorder / postorder", "visit all", "serialize", "is it a mirror", "are two trees the same" | nodes ≤ 10⁴ | Template 1; two trees → its paired-DFS variation | level by level → BFS |
| "number of islands", "connected regions", "flood fill", "clone the graph" | grid ≤ 300 × 300 | Template 2, count the launches | the shortest route between two cells → BFS |
| "root-to-leaf path with sum", "does a path exist", "all paths" | nodes ≤ 5,000 | Template 3, state passed down, early return | the path may start below the root → prefix sum on the path (LC 437) |
| "all permutations / combinations / subsets" | n ≤ 10 (n!) or n ≤ 20 (2ⁿ) | Template 4, choose-recurse-un-choose | only the count, with repeated states → DP |
| "delete / insert / trim a node and return the root" | BST, O(h) | Template 5, reassign the returned subtree | a whole-subtree property decides the cut → Template 6 |
| "diameter", "balanced?", "subtree sum", "lowest common ancestor" | nodes ≤ 10⁴ | Template 6, post-order: return one value, record another | the answer depends on the path from the root → Template 3 |
| "closed islands", "surrounded regions", "enclaves" | grid ≤ 200 × 200 | Template 7, flood the border first | the distance to the border → multi-source BFS |
| "distinct islands", "same shape after translation" | grid ≤ 50 × 50 | Template 8, path signature | rotations and reflections count as equal → normalise over 8 transforms (LC 711) |
| "one path, collect the most, never revisit a cell", "word search" | grid ≤ 15 × 15, ≤ 25 useful cells | Template 9, mark-recurse-restore | cells may be revisited, or the grid is large → DP or BFS |
| "evaluate division", "exchange rates", "transitive ratios" | variables ≤ 40 | Template 10, weighted DFS, multiply along the path | many queries on a fixed graph → weighted union-find |

Two related tree problems worth knowing as variants of Template 1: paired DFS carries two cursors at once, as in LC 100 Same Tree (straight pairing) and LC 101 Symmetric Tree (mirror pairing, recursing on `(a.left, b.right)` and `(a.right, b.left)`). LC 572 Subtree of Another Tree is the Same Tree skeleton relaunched at every node, and LC 951 Flip Equivalent asks you to try both pairings and OR them.

## The Mistakes That Actually Fail Submissions

These are concrete, verifiable failure modes on the classic problems, and front-page articles rarely spell them out:

1. **Marking after the recursive calls.** In flood fill, if the mark happens after the four calls, two adjacent land cells recurse into each other forever. On LC 200 Number of Islands, the input `[["1","1"]]` overflows the stack exactly this way. Mark before you recurse, so no cell is entered twice.
2. **Comparing characters to integers.** LC 200's grid holds the characters `'1'` and `'0'`. Compare against the integer `1` and a correct algorithm finds zero islands.
3. **Python's recursion depth on big grids.** A 300 × 300 all-land grid is roughly a 90,000-deep recursion. Either raise the limit with `sys.setrecursionlimit` or write the BFS form instead, which has no such limit.
4. **Skipping the None pair in a paired DFS.** The iterative symmetric-tree check must push `None` children on purpose: a `(None, node)` pair has to be popped and compared to return `False`. Guarding the pushes with `if p.left:` silently accepts asymmetric trees.
5. **Pop order in a paired DFS.** `stack.pop(), stack.pop()` hands back the second-pushed entry first. For a symmetric predicate that's harmless; for a directional one ("is `b` a subtree of `a`") you must pop into the correct slots.
6. **The O(n·h) list-copy trap in traversal.** `return inorder(node.left) + [node.val] + inorder(node.right)` copies a list at every level, which is O(n²) on a skewed tree. Append to one shared list instead.

## AlgoMonster: What You Get and What It Costs

AlgoMonster teaches interview prep through patterns, and its pitch lines up with the table above: across thousands of questions, the same shapes repeat, so the course teaches roughly 48 reusable templates, gives you a Flowchart that maps any new problem to its pattern, and drills them with a curated set of 300 problems rather than thousands of one-off solutions. Per its subscribe page, the Pro subscription unlocks 500+ lessons, 1,000+ illustrations, 3,000+ editorials, and company question banks from Google, Meta, and Amazon that update monthly. It also bundles a Foundation course on data structures, Low-Level Design, LLM Fundamentals, Agentic Workflows, AI coding-interview practice, an AI teaching assistant, and a Discord community. The site displays learner testimonials, including one from a self-described Amazon senior SDE crediting the pattern approach for his turnaround.

If your concern is whether the content is deep enough, note what's explicitly outside the Pro bundle: specialized partner courses such as Quant SWE Interview Prep are sold separately, and live bootcamps get members a discount rather than free access. 👉 [See the full Pro content list](https://algo.monster/subscribe?fpr=li69)

Here is the complete plan lineup as currently shown:

| Plan | What's inside | Price | Billing | Buy |
| --- | --- | --- | --- | --- |
| Free | Sample lessons; enough to judge whether the text-and-template style works for you | $0 | n/a | [Start with the free plan](https://algo.monster?fpr=li69) |
| Pro Yearly | Full Pro access: ~48-template library, Flowchart, 300 curated problems, Speedrun drills, Foundation course, company banks (Google, Meta, Amazon, updated monthly), Low-Level Design, AI tools, Discord | $99, shown at 50% off with "limited-time" wording | Annual only; no monthly plan | [See Pro Yearly](https://algo.monster/subscribe?fpr=li69) |
| Pro Lifetime | Same Pro content with free updates | Around $459 per a March 2026 third-party breakdown; the price moves with seasonal sales | One-time | [Check the current Lifetime price](https://algo.monster/special-offer?fpr=li69) |

**Billing details worth knowing before you pay** (checked against third-party reviews from October 2026):

- There is no monthly plan. Full access means paying at least a year up front.
- No published refund policy. The Terms and Conditions page had no refund, cancellation, or renewal section when checked on October 14, 2026; the pricing page only says "Cancel or upgrade anytime."
- Cancelling stops the next billing period and does not refund a charge already taken, according to a February 2026 user report on AlgoMonster's own forum. In a thread running from 2024 to 2026, one user got a refund by emailing `support@algo.monster` and another said the same address never replied.
- AlgoMonster's own pages have disagreed on price: a platform-comparison blog post listed the annual price as $119 while the pricing page shows $99. Treat the pricing page as the current number, and treat any price you see as that day's price.
- Users on the site's forum report unexpected yearly renewals. A calendar reminder before your renewal date is cheap insurance.

## Which Plan Makes Sense for You

Match your situation to one of these rules:

- **You freeze on "which pattern is this?"** That's the specific problem AlgoMonster is built for, and the free plan tests it in under an hour. If the style clicks, Pro Yearly at $99 is the cheapest way in.
- **You have a multi-year runway and want reference material permanently.** At $99 a year, a $459 Lifetime pass breaks even in year five. For a one-season prep window, Yearly costs less up front.
- **You already name patterns quickly and just need volume.** Don't buy. Volume on real questions is what LeetCode Premium (about $159/year per the same third-party breakdown) sells, and no template course replaces that drilling.
- **You need system design depth or behavioral mastery.** AlgoMonster's system design content is introductory, and behavioral coverage is surface-level. Budget for a separate resource if those rounds matter.
- **You can't pay a year up front.** Then this product isn't for you right now; there is no monthly option.

One third-party estimate puts an AlgoMonster-based prep stack at $600+ in the first year once you add volume practice and system design prep on top. The platform itself is one component, priced accordingly.

## FAQ

**Should a DFS template use recursion or an explicit stack?**

Either. Recursion is shorter and fine for most tree problems; an explicit stack is the answer when depth gets large in Python or when the interviewer asks for the iterative form. Iterative preorder has a trap of its own: push the right child before the left so the left pops first. Push left first and `[1,2,3]` comes back as `[1,3,2]`.

**When should I use BFS instead of a DFS template?**

Four signals, all from the "not this if" column above: level-by-level output, the shortest route between two cells, distance to the border (multi-source BFS), and grids too large for Python's recursion depth. BFS is also the safer form for a 300 × 300 flood fill.

**I can recite the templates but still pick the wrong one. What fixes that?**

Drill recognition, not typing. Take a problem, write no code, name the template, check the constraint, then verify. AlgoMonster's Flowchart exists for exactly this step, and its Speedrun drills are built to surface that gap in minutes rather than after an interviewer does. 👉 [See how the Flowchart and Speedrun work](https://algo.monster/special-offer?fpr=li69)

**Is AlgoMonster worth it just for DFS and graph questions?**

Honestly, the DFS family is a handful of the roughly 48 templates. If DFS is your only gap, the tables above plus free drill material may be enough. The product earns its price when pattern recognition across all topics, not just this one, is your bottleneck.

## The One-Line Decision

If your failure mode is "I can code the DFS once I know which shape it is," the recognition system is the product, and Pro Yearly at $99 is the cheapest entry. If you can already name patterns and need volume, spend the money on volume instead. Before you pay: work through the free lessons first, set a renewal reminder since there's no monthly plan and no published refund policy, and confirm the price on the page rather than in any article, including this one. 👉 [Check AlgoMonster's current plans](https://algo.monster?fpr=li69)
