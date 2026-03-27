# Ed Zitron's AI Thesis: Analysis

## Who Is Ed Zitron?

Ed Zitron runs the newsletter "[Where's Your Ed At](https://www.wheresyoured.at)" and hosts the "Better Offline" podcast. He's become one of the most prominent AI critics, doing forensic financial analysis of AI companies since mid-2024. He frames the AI industry through a "Subprime AI Crisis" lens — arguing that AI products are being sold at artificially low prices sustained by unsustainable debt and venture funding.

## Sources Reviewed

- [YouTube: "Nobody Will Pay For Unsubsidised AI" — The Tech Report interview](https://www.youtube.com/watch?v=oAbpVCn-Ox0) (~March 2026)
- [The Hater's Guide To The SaaSpocalypse](https://www.wheresyoured.at/hatersguide-saas/) (March 13, 2026)
- [Why Are We Still Doing This?](https://www.wheresyoured.at/why-are-we-still-doing-this/) (March 17, 2026)
- [The AI Industry Is Lying To You](https://www.wheresyoured.at/the-ai-industry-is-lying-to-you/) (March 24, 2026)
- [The Beginning of History](https://www.wheresyoured.at/the-beginning-of-history/) (March 10, 2026)
- [The Case Against Generative AI](https://www.wheresyoured.at/) (Sep 29, 2025)
- [How Much Money Do OpenAI And Anthropic Actually Make?](https://www.wheresyoured.at/) (Aug 1, 2025)
- Various earlier newsletter posts on Anthropic/OpenAI economics

## His Core Argument

**"AI has no profit lever."** Unlike traditional SaaS companies that can grow fast, burn money, then turn profitable at scale, AI companies face a structural economic problem: inference costs are too high and wildly unpredictable per-user. The standard tech startup playbook doesn't apply.

The specific subscription-vs-API claim from the interview:

> "If these services were actually worthwhile, they wouldn't have subscriptions. They would only charge for the API because it would be so valuable that you would have to pay them. And that's not the case right now."

This thesis has five pillars:

### 1. Every AI User Loses Money

A $20/month Claude subscriber can burn up to $163 in compute. Even $200/month Claude Max subscribers can cost Anthropic thousands — he documented users on the "viberank" leaderboard burning $51,291 of compute in a single month. Coding use cases are the worst for margins because code generation is token-heavy and mistakes guarantee further token burn.

### 2. The Subscription Model Is Structurally Broken

Users have been conditioned to all-you-can-eat pricing. They've never built the mental model of what individual tasks cost. His Uber analogy: if you'd always paid a flat monthly rate for unlimited rides, switching to per-ride pricing would be a massive shock even if the service is identical. He argues there's no clean migration path from subscriptions to usage-based pricing.

His math for an engineering team:
- 100 engineers × $200/month Claude Max = $240,000/year
- Same engineers on API at $10/day = $365,000/year
- At $25/day = $912,500/year
- At $40/day = over 10% of salary costs

### 3. Annualized Revenue Figures Are Misleading

He did forensic analysis of Anthropic's leaked ARR numbers vs. the $5B lifetime revenue figure from CFO Krishna Rao's March 2026 legal affidavit. Adding up all publicly reported annualized revenue milestones gives ~$6.66B — exceeding the stated lifetime figure. His conclusion: Anthropic is measuring "annualized revenue" in a non-standard way that makes numbers look bigger.

Similarly, he argues OpenAI made roughly $3.6B in actual 2024 revenue, not what the ARR leaks implied. He showed Anthropic spent $2.66B on AWS through September 2025 against ~$2.55B in revenue — 104% of revenue on just one cloud provider.

### 4. Enterprise AI Revenue Is Negligible

His enterprise revenue roundup is devastating:
- **IBM:** $12.5B "generative AI book of business" — 80% is consultancy reselling others' models
- **Adobe:** AI-first revenue ~$375M ARR (~1.5% of quarterly revenue)
- **Salesforce:** Agentforce $800M ARR — but the $2.9B headline included a $1.1B non-AI acquisition
- **ServiceNow:** $600M ACV from AI but net income flat since 2023
- **Workday:** $400M ARR from AI ($33M/month) on $2.5B quarterly revenue
- **Intuit:** Bragged about $90M in "AI efficiencies" while paying $100M+ for ChatGPT access
- **Microsoft, Google, Amazon:** Don't break out AI revenue at all (Microsoft last reported in Jan 2025: $13B run rate, never reported again)

### 5. The Infrastructure Is Built on Debt and Fiction

- Only ~3GW of data center capacity came online in the US in 2025, vs. 241GW "planned"
- NVIDIA sells GPUs 2-4 years ahead of installation capacity
- $178.5B in US data center debt deals in 2025
- CoreWeave rated B+ (junk), 77% of revenue from Microsoft and NVIDIA
- Data center debt funded by pension funds and insurance companies

## His Take on Developer Tools Specifically

Zitron doesn't deny that developer tools exist or that people use them. He addresses them directly:

**Claude Code:** Acknowledges it became "the most-popular coding environment in the world" but argues it only generates $33M/month (as of July 2025), "all of it unprofitable." His framing: "is that it? Is that all that's happening here?"

**Cursor:** $2B annualized revenue but raised $3B in 2025 alone. AWS bills doubled after Anthropic raised enterprise API prices.

**GitHub Copilot:** 1.8M subscribers but Microsoft loses >$20/month per user, some costing $80/month.

**Replit:** Agent 3 launch was a disaster — costs spiraled from $100-250/month to $1000/week per user.

**Vibe Coding:** Dismissed entirely: "Show me a vibe coded company... You won't be able to find this as it isn't possible. Vibe Coding is a marketing term based on lies."

He also cites Amazon outages caused by AI coding tools (120K lost orders, 6.3M lost orders in separate incidents) and Meta's security breach from an internal AI agent.

He interviews three software engineers — Carl Brown ("The Internet of Bugs"), Nik Suresh ("I Will Fucking Piledrive You If You Mention AI Again"), and Colt Voege ("No, AI is not Making Engineers 10x As Productive"). All describe AI coding tools as marginally useful at best.

## Where He's Right

**The financial forensics are genuinely good.** His Anthropic revenue analysis — cross-referencing leaked ARR numbers against the CFO affidavit, AWS billing data, and actual revenue figures — is more rigorous than what most financial journalists have done. The discrepancies he found between reported ARR milestones and lifetime revenue are real and deserve explanation.

**Enterprise AI revenue claims are mostly smoke.** His company-by-company breakdown showing that virtually no major software company can point to material, clearly-defined AI revenue is compelling and under-reported.

**Subscription economics are unsustainable as-is.** The math on Claude Max subscribers burning orders of magnitude more than their subscription fee is real. Anthropic and OpenAI are subsidizing heavy usage.

**The data center buildout is behind schedule.** The gap between "announced" and "under construction" and "actually operational" is enormous.

**The debt exposure is real.** The amount of junk-rated debt going into AI infrastructure, funded by pension and insurance money, is concerning regardless of one's views on AI utility.

## Where He's Wrong

### 1. The subscription/API argument is backwards

His central claim — "if AI were valuable, they'd only charge API, not subscriptions" — is incoherent. The existence of subsidized subscriptions doesn't prove the product lacks value; it proves companies are competing for market share, which is standard tech strategy. The fact that users are burning $5,000-$12,000/month of compute on $200 subscriptions is actually evidence the product is *extremely* valuable to those users. They're getting massive consumer surplus.

Anthropic already sells API access and enterprises already pay for it. The pricing stack is hybrid: Team is seat-based, Enterprise is seat + usage at API rates, and raw API is pure consumption. Enterprise buyers want predictable budgets, central billing, admin controls, and SSO — that's why seat-based pricing exists, not because the product is worthless.

### 2. He conflates profitability with utility

This is his deepest analytical error. "Claude Code only makes $33M/month, all unprofitable" is an argument about Anthropic's business model. It says nothing about whether the tool is transforming how software gets built.

Amazon Web Services lost money for years. Google Search was free. The question is whether the value being created will eventually be captured through sustainable pricing — not whether the current pricing is sustainable.

### 3. He doesn't engage with enterprise API economics separately

His "no profit lever" argument applies primarily to consumer all-you-can-eat subscriptions. Enterprise API customers paying per-token have a completely different cost structure. If I use Claude API at $15/MTok output for Opus and my batch processing costs me $500/month but saves me 40 hours of engineering time, that's straightforwardly profitable for both parties.

Anthropic's enterprise API revenue is already the majority of their business and growing fast. These customers didn't flee when they saw per-token pricing — they signed up *because* of it.

### 4. He has no apparent firsthand experience with agentic coding

His framing is consistently "AI coding tools generate verbose code that doesn't follow conventions" — which described Copilot autocomplete circa 2023. It doesn't describe what Claude Code with Opus, or Cursor in agent mode, actually does in March 2026.

The jump from "autocomplete that suggests the next line" to "agent that reads your entire codebase, plans multi-file changes, runs tests, and iterates until they pass" happened over roughly the last 6-9 months. His software engineer sources are all known skeptics. He explicitly identifies Simon Willison and Max Woolf as credible people who "actually work with LLMs on a daily basis" — but doesn't interview them.

### 5. He ignores cost deflation trajectories

He argues that while per-token costs have dropped, models now burn more tokens per useful output (reasoning, chain-of-thought), so total cost per task has gone up. This is partially true for frontier reasoning models but misses the bigger picture: Sonnet-class models in early 2026 are far cheaper per unit of useful work than GPT-4 was in 2023, and the cost curve continues downward. He doesn't address smaller/cheaper models (Haiku, GPT-4o-mini), open-source models, or local inference as cost escape valves.

### 6. Selection bias in sourcing

His engineer sources are:
- "The Internet of Bugs" — known AI skeptic
- "I Will Fucking Piledrive You If You Mention AI Again" — known AI skeptic
- "No, AI is not Making Engineers 10x As Productive" — known AI skeptic

This is like interviewing three people named "Cars Are Bad" and concluding nobody drives. He acknowledges but doesn't engage with the large population of developers who use these tools daily and report substantial productivity gains.

## How Sophisticated Is His Tokenomics?

Not very. Zitron's economic analysis operates at a **financial journalist** level — revenue figures, AWS bills, subscription math — but never descends into the actual mechanics of inference economics. This matters because the token-level economics are where his thesis most clearly breaks down.

### What Zitron Does

His cost analysis is essentially:
- Anthropic lifetime revenue: $5B (from CFO affidavit)
- Anthropic lifetime compute costs: >$10B (from same affidavit)
- Therefore: unprofitable, QED

He also does useful work cross-referencing leaked ARR figures against the affidavit to show inconsistencies, and he obtained AWS billing data showing Anthropic spent $2.66B on AWS through September 2025. This is real investigative journalism and it's valuable.

But when it comes to **how inference actually works and what it costs**, he treats it as a black box. His model is: "tokens go in, money comes out, the money is less than the cost." He never engages with:

- The difference between prefill (input, parallelizable, compute-bound) and decode (output, sequential, memory-bandwidth-bound)
- Why output tokens cost 3-5x more than input tokens (memory bandwidth bottleneck)
- How prompt caching fundamentally changes the cost structure
- MoE architectures and activation sparsity (modern models activate 3-10% of parameters)
- The 100-500x efficiency gains from hardware + software improvements since 2022

### What Actual Token Economics Look Like

For comparison, a proper analysis of frontier LLM token unit economics (see `~/github/lhl/frontier-llm-token-unit-economics`) models:

**Hardware-level cost:**
```
$/MTok ≈ (cluster $/hr) / (effective tok/s × 3600) × 1,000,000
```

With variables including GPU cost/hour ($31-55 for 8xH100), memory bandwidth as the binding constraint, KV cache footprint, utilization rates, and batch efficiency.

**The cache revolution Zitron ignores:**

For agentic coding workloads (like Claude Code), >90% of tokens are cache reads. Real usage data:
- Without caching: ~$4,810/month
- With caching: ~$961/month (80% savings)
- Cache hit rate: 91.4%

This is the single biggest factor in inference economics for coding use cases, and Zitron never mentions it. His "$25,000 of compute on a $200 subscription" figure is almost certainly calculated at non-cached output token rates, dramatically overstating actual provider cost-to-serve.

**Actual cost-to-serve ranges (estimated):**
- Claude Opus output: $1-12/MTok cost vs $75/MTok retail pricing
- Cache reads: $0.02-0.20/MTok cost vs $0.30-0.75/MTok retail pricing
- GPT-class output: $0.5-6/MTok cost vs $14/MTok pricing

These are wide ranges (true internal COGS are proprietary), but even the high end shows substantial margins on API pricing. The margins on cached input — which dominates agentic coding workloads — are enormous.

**The efficiency trajectory he dismisses:**

Zitron's response to "costs are coming down" is that reasoning models burn more tokens, so total cost per task has gone up. This is partially true for frontier reasoning but misses the bigger picture:

- GPT-4 output: $60/MTok (2023) → GPT-4o-mini: $0.60/MTok (2024) = **99% cheaper**
- Capability-adjusted pricing declining ~200x/year post-2024
- Hardware: A100 → H200 = 2.4x bandwidth improvement
- Software: FlashAttention 1→3 = 4-18x speedup; PagedAttention/vLLM = 2-4x throughput
- Architecture: Dense models (15% activation) → MoE (3.2% activation, e.g. Kimi K2: 1T params, 32B active)
- Training cost: GPT-4 ~$100M → DeepSeek V3 ~$5.6M (**20x cheaper**)
- Combined realistic efficiency gain since 2022: **100-500x**

Zitron's argument that "inference costs are going up" is only true if you hold model capability constant and switch to reasoning models. It's false for the models and use cases that actually dominate coding workloads (Sonnet-class, heavily cached, non-reasoning).

### What He Gets Wrong About Subscription vs API Economics

Zitron's "$25,000 of compute on a $200 subscription" and "$163 of compute on a $20 subscription" figures are calculated by taking the user's token consumption and multiplying by retail API output pricing. This is misleading in three ways:

1. **It ignores caching.** A Claude Code session that reads the same codebase files repeatedly is paying cache-read rates (~$0.30/MTok), not fresh input rates ($3/MTok) or output rates ($15/MTok). The actual provider cost for 10B cached tokens/month is dramatically lower than 10B output tokens/month.

2. **It conflates retail API price with provider cost.** Retail API pricing includes margin. The provider's cost-to-serve is a fraction of the API price. "This user consumed $25,000 at retail API rates" does not mean the user cost Anthropic $25,000.

3. **It ignores that API pricing already works.** Anthropic's enterprise API revenue is the majority of their business. Those customers pay per-token, see their bills, and keep buying more. This directly contradicts his thesis that usage-aware pricing would destroy demand.

### The Measurement Problem He Doesn't Know Exists

Beyond tokenomics, there's a deeper measurement problem Zitron is unaware of (see `~/github/lhl/ai-coding-measurement`):

- **Most AI-assisted coding is invisible in git metadata.** Copilot has 20M+ users and generates ~46% of code in enabled files but leaves zero git traces. The visible ~5% (attributed agent commits) underestimates actual AI assistance by roughly 8x.
- **Revenue measures willingness-to-pay, not code output.** When Zitron says Claude Code revenue is "only $33M/month," he's measuring one thing; when developers report 4-5x productivity, they're measuring something else entirely. Neither metric captures the full picture.
- **The honest data point he should be engaging with:** Google reported 25-30% of new code is AI-generated but only ~10% engineering velocity gain. This suggests real but uneven returns — not the binary "works/doesn't work" framing Zitron uses.
- **Code quality signals are mixed but not damning:** Agent code has higher churn (7.33% vs 4.10%) and shorter symbol survival (3 days vs 34 days), but this may reflect iterative development patterns rather than quality problems. DORA 2024 found AI adoption accompanied by slight throughput decrease and stability reduction, but also found that teams with good architecture benefited while poorly-structured teams didn't — "AI doesn't fix a team; it amplifies what's already there."

### Bottom Line on His Economics

Zitron is doing **financial journalism**, not **economic analysis**. He's good at finding revenue figures, cross-referencing filings, and spotting inconsistencies in corporate claims. This is genuinely valuable work.

But he's operating without any model of how inference actually works, what it costs at the hardware level, how caching changes the equation, or how rapidly the cost curve is moving. His subscription loss calculations use retail output token pricing applied to total consumption, which dramatically overstates provider losses. And his "costs are going up" claim is only true for a narrow slice of usage (frontier reasoning models) while being false for the workloads that dominate actual coding use.

A real economic analysis of AI inference would need to model: GPU cluster costs, memory bandwidth constraints, cache hit rates, MoE activation ratios, utilization, batch efficiency, and the hardware/software improvement trajectory. Zitron's analysis needs none of these because he's not trying to understand the economics — he's trying to prove a thesis.

## The Deeper Issue: Two Different Arguments Wearing the Same Clothes

Zitron runs two arguments simultaneously:

**Argument A (Strong):** The AI industry's financial structure is unsustainable. Companies are losing money on every user, revenue figures are inflated by misleading ARR reporting, the infrastructure buildout is funded by junk debt, and there is no clear path from current pricing to profitability. This is a serious, well-documented argument backed by real financial forensics.

**Argument B (Weak):** AI products, including coding tools, don't actually work or provide meaningful value. Vibe coding is fake, AI makes engineers slower, the whole thing is a mirage. This is asserted more than proven, relies on cherry-picked sources, and conflicts with the lived experience of a large and growing developer population.

He constantly conflates these two arguments. When challenged on Argument B (people clearly find Claude Code valuable), he retreats to Argument A (but the economics don't work). When Argument A is challenged (Anthropic's revenue is growing fast), he pivots to Argument B (but the product doesn't really work).

The strong version of his thesis — that current pricing is unsustainable and a repricing event will be painful — can be true simultaneously with AI coding tools being genuinely transformative. These are not contradictory claims. Early AWS was also unprofitable. The question is whether the value creation is real enough to support sustainable pricing, and on that question, the enterprise API customer base suggests yes.

## Has He Updated His Priors?

No. His March 2026 articles are more of the same thesis with better data. He's gotten *more* committed to the position, not less. He has updated his *evidence* (incorporating the $5B lifetime revenue affidavit, Amazon outage incidents, etc.) but not his *conclusions*. The "Subprime AI Crisis" frame from September 2024 is unchanged.

This is notable because the period from mid-2025 to March 2026 saw:
- Claude Code going from niche to mainstream developer tool
- Anthropic's revenue growing from ~$600M/year to multi-billion pace
- Enterprise API adoption accelerating
- Cursor hitting $2B ARR
- Multiple companies (Cognition, Factory, etc.) building profitable businesses on AI APIs

None of this has dented his thesis because he interprets all of it through the same lens: revenue growth on unprofitable pricing proves his point rather than challenging it.

## A Concrete Counterpoint: What Agentic Coding Actually Looks Like

Zitron's analysis is entirely financial — he never talks to (or apparently talks with) anyone who is actually wielding these tools at scale. Here's what the reality looks like from someone with 25+ years of professional software development experience — the biggest change they've seen since the late '80s/'90s:

**The numbers:**
- ~500K+ SLoC of production software generated since November 2025, with barely a line written by hand
- ~10B+ cached tokens/month in usage (per ccusage tracking)
- At retail API token pricing, this costs roughly $4-5K/month
- The agentic coding agents (manually orchestrated) do the work of at least 4-5 FTEs
- In Japan, that's ~$400K/year of developer value; in SF, closer to $2M+

**Why this breaks Zitron's thesis:**

1. **This is API pricing, not subsidized subscriptions.** The $4-5K/month figure is based on retail token rates. Nobody is losing money on this transaction. Zitron's entire argument is built around the premise that subsidized $200/month subscriptions can't survive repricing — but the API customers are *already* paying real rates and finding it absurdly cheap relative to the value produced.

2. **The value multiplier is enormous.** $4-5K/month for 4-5 FTEs of output is a 10-40x return depending on labor market. Even if token costs doubled or tripled, the ROI would still be overwhelming. Zitron's scenario where enterprises balk at API pricing assumes they're getting marginal value from AI. They're not — for skilled practitioners, the leverage is transformative.

3. **This isn't vibe coding.** Zitron dismisses AI coding by conflating it with "vibe coding" — non-developers prompting chatbots to spit out apps. That's a straw man. What's actually happening is experienced engineers using agentic tools as force multipliers. The 25 years of architectural knowledge, system design intuition, and debugging skill don't go away — they get amplified. The AI handles the mechanical code generation; the human handles the judgment, direction, and quality control.

4. **The cost curve is going the right direction.** Token pricing continues to fall. Cached token pricing (which dominates agentic coding workloads since agents repeatedly re-read the same codebase context) is already dramatically cheaper than base rates. The economics that are already favorable at current pricing will only improve.

5. **"Best junior programmers I've had, and they're doing better."** This is the comparison Zitron never makes. He compares AI costs to zero (the imaginary world where you don't need the capability at all) rather than to the actual alternative (hiring humans to do the same work). At $4-5K/month, agentic coding is cheaper than a single junior developer *anywhere in the world* while producing more output with fewer bugs than most junior developers would.

This isn't an anomaly or an edge case. It's the experience of a growing population of senior developers who have integrated agentic coding into their workflow. Zitron's inability (or unwillingness) to engage with this population is his biggest analytical gap.

## Bottom Line

Zitron is a better financial analyst than AI product evaluator. His forensic work on revenue, AWS costs, and data center infrastructure is genuinely valuable and under-replicated by mainstream financial journalism. But his product analysis is shallow, his sourcing on utility is one-sided, and his central rhetorical move — treating unprofitability as proof of uselessness — doesn't hold up.

The strongest counterargument to his thesis isn't "Anthropic's revenue is growing" (he has a response to that). It's that **enterprises and power users are already on API pricing, they know exactly what it costs, they find it incredibly cheap relative to the value, and they keep buying more**. That's the thing he doesn't address.
