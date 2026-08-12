# Product Observations

Specific, evidenced improvement opportunities found by **using** the product
rather than reading about it. Written from an evaluator's seat — the same seat
anyone sits in during a trial.

These are offered constructively. Every one is fixable, most are cheap, and
several would make capabilities the product *already has* visible to the people
deciding whether to trust it.

| ID | Observation | Impact | Effort |
| --- | --- | --- | --- |
| [OBS-1](#obs-1) | A subsystem reports itself active while licence-blocked and inert | **High** | Low |
| [OBS-2](#obs-2) | Headline savings figure and recommended savings can disagree completely | High | Low |
| [OBS-3](#obs-3) | Capability that is off by default and invisible when on | Medium — **high for evaluators** | Low |
| [OBS-4](#obs-4) | A deliberate decision *not* to act is indistinguishable from having no data | Medium | Low |
| [OBS-5](#obs-5) | Pending states carry no explanation or expected time | Medium | Low |

---

## OBS-1 — A subsystem reports itself active while licence-blocked and inert
<a id="obs-1"></a>

**Why this is the most important one: it causes the product to be mis-measured.**

> **Update:** the entitlement was later activated and the subsystem began
> applying changes within hours. The defect stands — for five days the interface
> read `Active` while the controllers logged a permission failure every ten
> minutes and nothing was applied. The state was knowable the entire time; it
> simply was not surfaced.

### What happens

1. Automation is toggled on. The UI correctly shows *"Thanks for applying! We
   will reach out shortly to get you activated."* — this **submits a request**.
2. A different screen then displays **`Automation: Active`**.
3. Nothing is automated, and nothing will be until the licence is activated.

### Evidence `[cluster]`

All three controller components log this on a ~10-minute loop, for three days:

```
automation license check failed with status: 403
automation is disabled: License is expired or automation is not included
[ui-settings-sync] license is not available
```

Cluster state agrees — zero automation config objects across all six CRD types,
and every workload spec byte-identical to what was deployed.

### Why it matters

**For a user:** someone toggles automation, reads `Active`, and walks away
believing their cluster is being optimized. The failure is silent and indefinite.
The worst version is a team reporting savings internally that never arrive.

**For an evaluator, which is worse:** this study nearly recorded *"automation
enabled, no actions taken"* and attributed it to product conservatism — a
flattering but false reading. The true cause was a 403. **Anyone running the same
evaluation lands in the same trap, and some will publish the wrong conclusion.**

It also silently blocks testing. Every behaviour requiring the tool to *act* —
disruption-budget honesty, whether a memory cut respects a JVM heap ceiling —
becomes untestable with no indication why.

### Likely cause

`Active` appears to mean *"the component is installed and its webhook is
registered"* rather than *"licensed and operating."* Those are four distinct
states collapsed into one.

### Suggestion

Name the states:

| State | Suggested label |
| --- | --- |
| Component absent | `Not installed` |
| Installed, unlicensed | **`Requested — awaiting activation`** |
| Licensed, nothing opted in | `Active — 0 workloads` |
| Licensed and acting | `Active — N workloads` |

Never show `Active` while the licence check is failing; the check already runs
every ten minutes and already knows. Surface the reason inline so nobody needs to
read pod logs to find it. Show a count rather than a boolean — "licensed but zero
workloads opted in" is also a silent no-op.

---

## OBS-2 — Headline savings and recommended savings can disagree completely
<a id="obs-2"></a>

At 21 hours the overview advertised **92% potential savings**, while the
recommendation view's totals row read **`Savings Opportunity $0`** — and a
positive risk-mitigation figure, meaning the only proposals on the table
*increased* spend `[console]`.

Both numbers are true. One is a modelled ceiling, the other is what is currently
actionable. **Nothing on screen says so.**

**Why it matters:** a skeptical evaluator reads the gap as marketing and
discounts everything else in the console. That is an expensive outcome for a
product whose actual behaviour here — fixing reliability before chasing savings —
is genuinely defensible and arguably the right order.

**Suggestion:** separate "modelled ceiling" from "recommended now" visually, and
say which is which. This is a copy change, not engineering.

---

## OBS-3 — A capability that is off by default and invisible when on
<a id="obs-3"></a>

The JVM/heap awareness path (`corootNodeAgent`, surfaced as **"Enable eBPF"**)
defaults to **`false`** in the Helm chart *and* in the console-generated install
command `[docs]`. A user following the documented happy path does not get it.

Enabled, it demonstrably attaches to the JVM and identifies the garbage collector
`[cluster]`. **The UI never says so** — no badge, no filter, no mention in the
recommendation.

**Why it matters:** JVM memory is the classic place a naive rightsizer causes an
outage. Showing the detection is not decoration — it is what earns permission to
act. The comparison product tags such workloads visibly in its table.

There is a second-order effect. On a JVM with an explicit heap ceiling, this
product made **no change at all** despite the workload being the second-largest
waste on the cluster `[console]`. That is very likely the correct, careful
behaviour. It renders as an empty row, indistinguishable from having no data.

**Suggestion:** surface the detection. Consider defaulting it on, or prompting at
onboarding with the overhead trade-off stated.

---

## OBS-4 — Declining to act looks identical to having no data
<a id="obs-4"></a>

Related to OBS-3 but broader. When the product deliberately declines to change a
workload — because a heap ceiling makes a cut unsafe, or confidence is low — the
row is blank. When it simply has not gathered enough data, the row is also blank.

**Why it matters:** restraint is the hardest thing for this category of product
to demonstrate and the most valuable thing to prove. A tool that shows *"declined
— explicit heap ceiling at 512m"* is making an argument for its own
trustworthiness. A blank cell makes no argument at all.

**Suggestion:** distinguish "no recommendation — insufficient data" from "no
recommendation — deliberately declined, here's why."

---

## OBS-5 — Pending states carry no explanation
<a id="obs-5"></a>

Workloads awaiting a recommendation show a clock icon with no *"needs N more
days"* or *"insufficient samples"* `[console]`. The user cannot distinguish
**waiting** from **broken** — most acutely on the single largest waste item on
the cluster, still blank after 21 hours.

**Why it matters:** this lands squarely in the window where trials are won or
lost. A progress indicator turns an empty column into visible momentum; a bare
clock icon looks like nothing is happening.

---

## A note on fairness

These observations concern one product because it is the one this study drove
hardest, not because the other is cleaner.

The comparison product has an equivalent visibility problem, and it is arguably
worse: **it returned no recommendation for a workload actively crash-looping on
memory, while its own dashboard counted 493 OOMKill events** `[console]`. Two
mechanisms plausibly explain that — the workload was never opted in to its
autoscaler, and it documents a circuit breaker that disables optimization for
workloads exceeding 20 OOM kills per hour `[docs]`, which this one did.

**Either explanation is defensible engineering. Neither is shown to the user.**
The row simply reads `N/A`. That is the same failure as OBS-1 and OBS-4 in a
different product: a considered decision rendered as an absence.

The general lesson applies to the whole category. **These tools are frequently
doing more than their interfaces admit** — detecting things they never surface,
declining to act for good reasons they never explain, and blocked by states they
report as healthy. For a product whose entire value rests on being trusted with
write access to a production cluster, the interface *is* the trust argument.
