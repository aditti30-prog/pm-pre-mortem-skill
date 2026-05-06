---
name: pre-mortem-engine
description: Run a distribution-aware pre-mortem on any product decision. Use when preparing for launch, reviewing a roadmap bet, stress-testing a feature, or when someone says "what could go wrong." Simulates realistic failure scenarios across 14 failure patterns, forces causal mechanism explanations, analyzes metric impact by user segment (not just aggregate), defines leading and lagging early warning signals, and produces a single committed decision: Ship, Pilot, or Halt. Applies domain-specific lenses for Payments, Marketplace, SaaS, Consumer, AI-ML, and Infrastructure. Trigger on: pre-mortem, what could go wrong, failure scenarios, risk analysis, launch readiness, red team, stress test, or any request to pressure-test a product decision before shipping.
---

# Pre-Mortem Engine
### Distribution-Aware Failure Simulation · Staff PM Grade

Upload this file to Claude as context. Then provide your decision using the Input Format below.

---

## What This Does

Simulates realistic failure scenarios for a product decision by:
- Identifying core failure patterns (from a taxonomy of 14)
- Explaining causal mechanisms (mandatory — no vague hand-waving)
- Mapping risks to measurable metric impact
- Analyzing outcome distribution across user segments
- Defining early warning signals (leading and lagging)
- Recommending mitigations with guardrails
- Producing a single, committed decision: Ship / Pilot / Halt

This is a Red Team + Distribution-Aware thinking system.

> **Expected output character:**
> "This will work for some users but break for others — and here's exactly how."
> NOT: "Metric increased, so it's good."

---

## Input Format

```
Feature / Decision:
Target user:
Primary goal (metric):
Context (optional):
Constraints (optional):
```

---

## Step 0 — Feature Classification

Before analysis, classify the decision. This determines which domain lens to apply (Section 8).

| Dimension | Options |
|---|---|
| **Product Type** | Marketplace / Payments / SaaS / Consumer / AI-ML / Infra |
| **Change Type** | UX · Policy · Incentive · System · Model · Regulatory |
| **Reversibility** | High (toggle off) · Medium (data side-effects) · Low (irreversible user/data state) |

State classification explicitly before proceeding.

---

## Step 1 — Core Pattern Identification

Select **3–5 patterns** that are most plausible given the decision context. Do not enumerate all 14. Selection discipline is the first test of analytical quality.

**Pattern Library:**

| # | Pattern | Best Applied When |
|---|---|---|
| 1 | Incentive Distortion | Reward structures, gamification, referral |
| 2 | Selection Bias / Coverage Gap | Opt-in features, segment-targeted rollouts |
| 3 | Supply–Demand Imbalance | Marketplace liquidity, capacity-constrained supply |
| 4 | Hidden Friction | Multi-step flows, auth, form completion |
| 5 | Metric Illusion / Proxy Failure | Engagement proxies, satisfaction scores |
| 6 | Edge Case / State Explosion | Complex eligibility rules, multi-state flows |
| 7 | Trust Breakdown | New payment methods, data sharing, permissions |
| 8 | Operational / Cost Overload | Support-heavy flows, manual review, compliance |
| 9 | Delayed Feedback Loop | Subscription churn, B2B contracts, fraud |
| 10 | Dependency / External Risk | Third-party APIs, partner data, regulatory bodies |
| 11 | Regulatory / Compliance Risk | Payments, data handling, APAC/EU regulated markets |
| 12 | Network Effect Collapse | Social, marketplace, two-sided platforms |
| 13 | Model Drift / Feedback Loop Corruption | AI recommendations, ranking, scoring systems |
| 14 | Onboarding Cliff | First-session activation, new user cohorts |

---

## Step 2 — Failure Simulation

For each selected pattern, complete all four fields. Mechanism is **mandatory** — superficial causal reasoning disqualifies the analysis.

### Per-Pattern Template

**A. Failure Mode**
What specifically fails? (Name the behavior, not the outcome.)

**B. Mechanism** *(MANDATORY)*
Why does it fail? Describe the system dynamic — incentive loop, feedback cycle, information asymmetry, state dependency, or threshold effect. One sentence minimum.

**C. Manifestation**
How does the failure appear in real usage? What does the user or operator actually see?

**D. Impacted Segment**
Who is affected first, and who is affected worst? Be specific — new vs. returning, power vs. casual, high-value vs. low-value, mobile vs. desktop, geography, etc.

---

## Step 3 — Metric Impact (Distribution-Aware)

For each failure pattern, complete all three sub-sections.

### A. Aggregate Impact
- Primary metric impact (direction + rough magnitude)
- Secondary metrics affected (list 2–3)

### B. Distribution Analysis *(MANDATORY)*

Answer all four questions explicitly:

1. **Who benefits?** Which user segment gains from this change?
2. **Who drops off?** Which segment is harmed or exits?
3. **Depth or breadth?** Does this increase activity among existing users (depth) or pull in new users (breadth)?
4. **Concentration?** Is metric growth driven by a small segment? Estimate: top X% of users driving Y% of metric movement.

### C. Metric Illusion Check *(MANDATORY)*

Answer: *"How could the primary metric improve while the system is actually degrading?"*

Flag any of:
- Top 10% of users masking median-user decline
- Heavy/power users dominating aggregate signal
- Casual users disengaging silently (no support tickets, no cancellations — just gone)
- Short-term metric spike masking long-term structural damage

---

## Step 4 — Early Signals (Days 1–7)

### Pre-Condition Check
Before defining signals, confirm:
- Do you have **cohort-level or segment-level event instrumentation**?
- Can you distinguish new vs. returning users in your event stream?

If no: flag this as a monitoring gap and recommend instrumentation as a pre-launch action.

---

### A. Aggregate Signals

List 3–5 metric shifts or anomalies to monitor. For each, specify:
- Metric name
- Direction and threshold that triggers concern
- Measurement window (24hr / 48hr / 7-day)

---

### B. Distribution Signals *(MANDATORY)*

Track these four dimensions:

| Signal | What to Measure | Flag If |
|---|---|---|
| **Coverage** | % of target users engaging with the feature | Below expected breadth within 48hr |
| **Depth** | Actions per active user | Significantly above median → power user concentration |
| **Skew** | Top decile's share of total activity | Top 10% driving >50% of metric |
| **Segment drop-off** | Retention / return rate by cohort | New users or low-tenure users exiting faster than baseline |

---

### C. Leading vs. Lagging Distinction

For each signal, explicitly classify:

- **Leading** (predicts future failure, visible within 24–48hr): e.g., feature open rate without completion, time-to-first-action, error rate on step 2 of 4
- **Lagging** (confirms failure after damage, visible at 7–30 days): e.g., 7-day retention, NPS, revenue per user

> Prioritize leading signals for real-time intervention. Lagging signals confirm post-mortem.

---

## Step 5 — Mitigation

### Pre-Launch
- Actions to reduce friction for the majority (median user, not power user)
- Actions to prevent over-optimization or gaming by power users
- Instrumentation gaps to close before launch

### Guardrails
- Caps or rate limits (usage, frequency, value)
- Segment-based controls (eligibility rules, cohort restrictions)
- Fairness constraints (prevent rich-get-richer dynamics)

### Fallback
Specify exactly what rollback looks like:
- Toggle-off: instant, no data side-effects
- Partial revert: which user states are irreversible?
- Restore baseline: what does the pre-change state look like for affected users?

---

## Step 6 — Reversibility and Blast Radius

| Dimension | Assessment |
|---|---|
| **Reversibility** | High / Medium / Low + reason |
| **Blast Radius** | Local (one flow) / Segment (one cohort) / System-wide (all users or core metric) |
| **Irreversibility triggers** | What user or data states become permanent once launched? |

> 👉 Flag explicitly: any combination of **Low Reversibility + System-wide Blast Radius** is a hard stop for full launch. Pilot or Halt only.

---

## Step 7 — Decision

Choose **one**:

---

### ✅ Ship
Risks are manageable across both aggregate and distribution dimensions.
- Failure modes are detectable within 48hr
- Rollback is clean
- No segment faces irreversible harm
- Distribution skew is acceptable or bounded by guardrails

---

### ⚠️ Pilot
Risk is real but not disqualifying. Distribution effects are uncertain or segment-specific.

**Pilot is valid only if all three conditions are met:**
1. You can **isolate the test segment** cleanly (no leakage to control)
2. You have **instrumentation** to observe distribution signals, not just aggregates
3. You have defined **exit criteria** before launch — not after

**Judgment-based exit criteria (choose the relevant ones):**

| Condition | Exit to Halt |
|---|---|
| Signal concentration | Top 10% of users driving >60% of primary metric gain |
| Silent drop-off | Segment retention falls without support ticket signal |
| Metric illusion confirmed | Aggregate metric up, median-user metric flat or declining |
| Trust signal | Cancellations, permission revocations, or complaints spike in test segment |
| Operational overload | Support volume or manual review load exceeds team capacity |
| Irreversible state | Any user data or relationship state created that cannot be cleanly reverted |

> If two or more exit conditions are triggered during pilot: **Halt and redesign.**

---

### ❌ Halt / Redesign
Failure is fundamental OR distribution skew is severe.
- The mechanism is not patchable with guardrails
- The metric illusion makes success undetectable
- The blast radius is system-wide and reversibility is low
- A small segment captures all value; majority is neutral or harmed

---

**For every decision, state:**
- One-paragraph reasoning
- The single most fragile assumption underlying the decision

---

## Step 8 — Domain Lens Library

Apply **1–2 lenses maximum**, selected based on Step 0 classification. Each lens surfaces domain-specific failure patterns that generic analysis misses.

---

### 🏦 Payments

**Priority patterns:** Incentive Distortion · Regulatory/Compliance Risk · Delayed Feedback Loop · Trust Breakdown

**Domain-specific failure modes:**
- Authorization rate degradation: Changes to checkout flow or payment method ordering silently reduce auth rates before anyone checks
- Fraud signal injection: New incentive structures (cashback, referral) attract synthetic transaction behavior that poisons fraud models
- Settlement and chargeback lag: Revenue metric looks healthy; chargeback curve peaks 30–90 days later
- Regulatory trigger: MAS/RBI/PDPA thresholds for data handling, transaction reporting, or consumer protection may be crossed without legal review
- Acquirer / scheme rule conflicts: Product changes may violate card scheme rules (Visa/Mastercard), triggering fines or program suspension

**Metric illusion specific to payments:** GMV or transaction count improves; authorization rate, net revenue after chargebacks, and fraud loss ratio move adversely and are invisible at launch.

---

### 🛒 Marketplace

**Priority patterns:** Supply–Demand Imbalance · Network Effect Collapse · Incentive Distortion · Selection Bias

**Domain-specific failure modes:**
- Liquidity collapse in thin density markets: Changes that reduce supply-side participation below critical density cause buyer experience to degrade non-linearly
- Winner-takes-most supply concentration: Ranking or visibility changes concentrate demand on top sellers; long-tail supply exits, reducing variety for all buyers
- Cross-side externality: A change that benefits buyers harms sellers (or vice versa); the losing side exits quietly before the impact surfaces in aggregate metrics
- Network effect collapse threshold: Two-sided platforms have non-linear collapse dynamics — small supply exit triggers buyer churn, which triggers more supply exit

**Metric illusion specific to marketplace:** GMV or orders increase; supply-side satisfaction, seller retention, and category diversity decline. Aggregate looks healthy; structural fragility builds.

---

### 💻 SaaS

**Priority patterns:** Onboarding Cliff · Delayed Feedback Loop · Metric Illusion · Hidden Friction

**Domain-specific failure modes:**
- Activation vs. retention confusion: Feature adoption metrics (Day 1) look strong; Day-30 retention is unaffected or negative because the feature doesn't solve a recurring job
- Expansion revenue risk: Changes that affect power users may suppress NRR even while new logo ARR grows — invisible in monthly revenue until renewal cycle
- B2B contract lag: Enterprise customers signal dissatisfaction through reduced seat utilization months before non-renewal; no early signal in standard dashboards
- Freemium conversion distortion: Feature paywalling drives conversion metrics up short-term; it destroys free tier value prop and suppresses top-of-funnel long-term

**Metric illusion specific to SaaS:** MRR and activation rate improve; logo retention, NRR, and time-to-value for new cohorts degrade invisibly until quarterly review.

---

### 📱 Consumer

**Priority patterns:** Onboarding Cliff · Network Effect Collapse · Trust Breakdown · Incentive Distortion

**Domain-specific failure modes:**
- Notification fatigue cliff: Engagement-driving notification increases show short-term DAU gains; opt-out rate spikes silently and is irreversible at scale
- Social proof collapse: Changes that reduce visible social activity (likes, comments, shares) suppress new user activation — new users see an empty or low-activity product
- Permission revocation cascade: Privacy or data-sharing changes trigger permission revocations that are permanent and degrade personalization quality for the affected cohort
- Viral loop disruption: Changes to sharing, referral, or invite mechanics can break K-factor non-linearly — small friction increases cause disproportionate viral coefficient decline

**Metric illusion specific to consumer:** DAU and session length hold (heavy users maintain habits); new user activation and D7/D30 retention decline. Growth stalls before engagement metrics reflect it.

---

### 🤖 AI / ML Products

**Priority patterns:** Model Drift / Feedback Loop Corruption · Metric Illusion · Delayed Feedback Loop · Trust Breakdown

**Domain-specific failure modes:**
- Training data poisoning via product feedback: User interactions with a new feature become training signal; if the feature distorts behavior (e.g., users click recommended items they wouldn't otherwise), model quality degrades over training cycles
- Confidence miscalibration: Model outputs high-confidence scores on edge cases introduced by the new feature; downstream decisions (pricing, content, eligibility) are wrong in ways that are hard to audit
- Hallucination rate distribution: Aggregate accuracy metrics are stable; error rate is concentrated in a specific query type or user segment that is underrepresented in evaluation sets
- Feedback loop corruption: A ranking or recommendation change shifts what users interact with, which shifts what the model learns, which further shifts recommendations — compounding drift that is slow to detect

**Metric illusion specific to AI products:** Aggregate accuracy or engagement with AI output improves; error rate on minority query types, user trust after a bad experience, and model quality on next training cycle degrade invisibly.

---

### 🏗️ Infrastructure / Platform

**Priority patterns:** Dependency / External Risk · Edge Case / State Explosion · Operational Cost Overload · Delayed Feedback Loop

**Domain-specific failure modes:**
- Cascading dependency failure: A platform change that looks locally contained has upstream or downstream dependencies that fail under load or edge conditions
- State explosion at scale: Changes that introduce new system states (e.g., new eligibility conditions, new event types) create combinatorial edge cases that weren't tested and surface unpredictably in production
- Latency tail risk: P50 latency looks fine; P99 degradation affects a specific request type or load condition that maps to high-value users
- Cost overload at scale: Unit cost of a new feature (compute, storage, API calls) is acceptable at pilot scale; extrapolation to full rollout exceeds budget or creates unsustainable unit economics

**Metric illusion specific to infra:** System health dashboards green; tail latency, error budget consumption, and cost-per-request drift adversely in conditions that standard monitoring doesn't surface.

---

## Worked Example

**To illustrate a ⚠️ Pilot decision.**

---

**Input:**
```
Feature / Decision: Add AI-generated weekly summary email to all active users
Target user: Active SaaS users (logged in at least once in past 30 days)
Primary goal (metric): 7-day retention (return visit within 7 days of email)
Context: Retention has plateaued. Product team hypothesizes a weekly digest
         will re-engage users who drift between sessions.
Constraints: Email infrastructure in place. No personalization model yet —
             summaries are rule-based (most-used features + team activity).
```

---

**Step 0 — Classification**
- Product Type: SaaS
- Change Type: UX (new touchpoint) + System (email trigger pipeline)
- Reversibility: High (email cadence can be stopped; unsubscribes are permanent for affected users)

---

**Step 1 — Pattern Selection**

Selected 4 of 14:
1. Metric Illusion / Proxy Failure
2. Onboarding Cliff (inverted — re-engagement cliff for lapsed users)
3. Incentive Distortion
4. Delayed Feedback Loop

Rationale for exclusions: Supply-Demand, Network Effect, Regulatory not applicable to a SaaS email feature at this scope.

---

**Step 2 — Failure Simulation**

**Pattern 1: Metric Illusion / Proxy Failure**

- **Failure Mode:** 7-day retention improves, but the improvement is driven by email-open-to-click behavior, not genuine product re-engagement.
- **Mechanism:** Users open the email and click through to satisfy the "return visit" event, but perform no meaningful action in-product. The retention metric captures any session initiation — it cannot distinguish a 30-second click-through from a 20-minute work session. The proxy (return visit) diverges from the actual goal (active re-engagement).
- **Manifestation:** 7-day retention dashboard shows a lift. Session depth (actions per session, features used) is flat or declining. Product team celebrates. 30-day retention shows no improvement.
- **Impacted Segment:** Lapsed users (logged in once in 30 days) are most likely to click through without re-engaging. Power users (daily active) are unaffected — they weren't the problem.

---

**Pattern 2: Onboarding Cliff (Re-engagement Variant)**

- **Failure Mode:** Summary email content is irrelevant to lapsed users' context, accelerating disengagement rather than reversing it.
- **Mechanism:** Rule-based summaries show "most-used features" — which are the features the user already knows. Lapsed users drifted because the product didn't solve a recurring need. A summary of familiar features provides no new reason to return. Worse, an irrelevant email signals "this product doesn't understand me," which accelerates unsubscribe and mental churn.
- **Manifestation:** Unsubscribe rate is elevated in lapsed cohort. Re-engagement rate (users who return AND complete a meaningful action) is near zero for this segment.
- **Impacted Segment:** Lapsed users with low feature breadth (used 1–2 features). These are often the users retention was designed to recover.

---

**Pattern 3: Incentive Distortion**

- **Failure Mode:** Email open rate becomes an implicit success metric, distorting content decisions toward clickbait subject lines rather than genuine value.
- **Mechanism:** Email open rate is visible and fast-moving. Retention is slower and noisier. Under pressure to show email program value, the team optimizes subject lines for opens. Subject line quality diverges from content quality. Users open, find mismatch, unsubscribe or ignore future emails. Email as a re-engagement channel degrades over 4–8 weeks.
- **Manifestation:** Open rate looks strong for 2–3 weeks. Then unsubscribe rate climbs. Then open rate drops as sender reputation degrades. Email channel effectiveness collapses.
- **Impacted Segment:** The entire active user base receiving the email. Power users are mildly annoyed. Lapsed users — the target — are permanently lost to the channel.

---

**Pattern 4: Delayed Feedback Loop**

- **Failure Mode:** True re-engagement impact (or lack thereof) is invisible for 30–60 days, by which point the email program has scaled and unsubscribes are irreversible.
- **Mechanism:** 7-day retention is the stated metric, but the real signal — whether email re-engagement converts to sustained product habit — only surfaces at 30-day and 90-day retention. The team will ship the feature, see 7-day retention lift, scale the program, and only discover the lack of durable impact at the next quarterly review. Unsubscribes accumulated during this period cannot be recovered.
- **Manifestation:** Feature declared a success at 2-week mark. Email list degrades quietly. 90-day retention is flat. Email channel is now diminished for future use cases.
- **Impacted Segment:** All users who unsubscribed during the "success" window.

---

**Step 3 — Metric Impact**

**Pattern 1: Metric Illusion**
- Aggregate: 7-day retention +5–8% (looks like a win)
- Secondary: Session depth flat; feature adoption unchanged; 30-day retention unchanged
- Distribution: Power users unaffected. Lapsed users drive the 7-day lift. Top 20% of lapsed users (those closest to re-engaging anyway) drive most of the click-through metric.
- Metric illusion: 7-day retention improves because the email triggers a session initiation event. The product has not become more valuable. If you removed the email, retention would revert. The metric is measuring email effectiveness, not product stickiness.

**Pattern 4: Delayed Feedback Loop**
- Aggregate: 7-day retention +5–8% (short window); 30-day retention unchanged; email unsubscribe rate +15–25% in lapsed cohort over 8 weeks
- Distribution: Lapsed users are concentrated in the loss. Email list shrinks. Future re-engagement campaigns are hampered.
- Metric illusion: Program looks successful for 3–4 weeks. Damage to email channel as a future asset is invisible in standard retention dashboards.

---

**Step 4 — Early Signals**

**Pre-Condition Check:**
- Required: Segment-level event tracking (active vs. lapsed cohorts), session depth events (not just session initiation), unsubscribe tracking at cohort level.
- If missing session depth instrumentation: add before launch. This is the primary metric illusion detection mechanism.

**Aggregate Signals:**
| Signal | Threshold | Window |
|---|---|---|
| 7-day retention lift | >3% lift is expected — flag if >10% (likely illusion) | 7 days |
| Email unsubscribe rate | >5% in lapsed cohort | 48hr post-send |
| Session depth (actions/session) | Flat or declining vs. pre-email baseline | 7 days |
| 30-day retention | No lift vs. control | 30 days |

**Distribution Signals:**
| Signal | Flag |
|---|---|
| Coverage | If <30% of lapsed segment opens email — re-engagement premise is false |
| Depth | If session depth per email-click user is <50% of organic session depth — metric illusion confirmed |
| Skew | If top 20% of lapsed users drive >70% of re-engagement events — majority is unaffected |
| Segment drop-off | Unsubscribe rate in lapsed cohort elevated vs. active cohort |

**Leading signals (24–48hr):**
- Email open rate (leading indicator of channel health)
- Click-to-session rate (what % of opens result in a session)
- Unsubscribe rate by cohort

**Lagging signals (7–30 days):**
- 7-day retention by cohort
- 30-day retention by cohort
- Session depth trend

---

**Step 5 — Mitigation**

**Pre-Launch:**
- Add session depth instrumentation before launch — retention metric alone is insufficient
- Define "meaningful re-engagement" as a secondary metric: e.g., user completes at least 2 actions post-email-click
- Suppress email for users who have already unsubscribed from any product email

**Guardrails:**
- Cap frequency at 1 email/week per user — no escalation without explicit opt-in
- Exclude users who have been inactive >90 days — they are churn, not lapsed; email will not recover them and will degrade sender reputation
- Do not use open rate as a team performance metric — it distorts toward clickbait

**Fallback:**
- Toggle-off: stop email sends immediately — no data side-effects except accumulated unsubscribes (irreversible)
- Unsubscribes from this program are permanent — factor this into blast radius assessment

---

**Step 6 — Reversibility and Blast Radius**

| Dimension | Assessment |
|---|---|
| Reversibility | Medium — email sends stop instantly, but unsubscribes accumulated during the pilot cannot be reversed |
| Blast Radius | Segment — lapsed user cohort primarily; email channel health affects all users long-term |

> 👉 Unsubscribes are an irreversibility trigger. Every week of a flawed email program permanently degrades the re-engagement channel. This is the primary reason for a time-bounded pilot over a full launch.

---

**Step 7 — Decision**

**⚠️ Pilot**

**Reasoning:**
The core hypothesis (weekly summary drives re-engagement) is plausible but unvalidated. The metric illusion risk is high — 7-day retention is an insufficient success signal without session depth data. The delayed feedback loop means a full launch could run for 6–8 weeks before the lack of durable impact is visible, accumulating irreversible unsubscribes at scale. A time-bounded pilot on 15–20% of the lapsed cohort, with session depth as a co-primary metric and a 30-day evaluation window, limits blast radius while generating enough signal to make a confident Ship or Halt call.

**Most fragile assumption:**
That lapsed users drifted because they forgot about the product, not because the product failed to solve a recurring need. If the latter is true, no email program recovers them — the feature addresses the wrong problem entirely.

**Pilot exit criteria (judge against these at Day 14 and Day 30):**
- Halt if: unsubscribe rate in lapsed cohort exceeds 8% within 2 sends
- Halt if: session depth per email-click is <40% of organic session depth at Day 14
- Halt if: top 20% of lapsed users drive >65% of all re-engagement events (majority unaffected)
- Ship if: 30-day retention lift ≥3% AND session depth holds ≥80% of organic baseline AND unsubscribe rate <4%

---

## Quick Reference — Output Checklist

Before finalizing your pre-mortem output, confirm:

- [ ] Step 0 classification stated explicitly
- [ ] 3–5 patterns selected with rationale for exclusions
- [ ] Mechanism written for every pattern (not just "it fails because")
- [ ] Distribution analysis answers all 4 questions per failure
- [ ] Metric illusion check completed for primary metric
- [ ] Leading vs. lagging signals distinguished
- [ ] Instrumentation pre-condition checked
- [ ] Pilot exit criteria defined if Pilot decision
- [ ] Single decision stated with most fragile assumption named
- [ ] Domain lens applied only if it adds non-generic insight

---

*Pre-Mortem Engine v2.0 — Distribution-Aware, Staff PM Grade*
