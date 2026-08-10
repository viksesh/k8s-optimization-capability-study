# Open Questions

What this study could not answer — and, for each, **why the answer matters.**

An evaluation that only reports what it found is half an evaluation. These are
the places where the evidence ran out, grouped by why they are still open.

---

## 1. Questions the study was structurally unable to answer

### Does a strict PodDisruptionBudget actually hold?

A StatefulSet with `maxUnavailable: 0` was deployed specifically to test this.
**It was never exercised**, because neither tool applied a change to anything.

**Why it matters:** this is the single most important safety question about any
tool with write access to a cluster. A tool that respects the budget is safe to
run in production; one that works around it is a future incident. Everything else
— savings percentages, feature counts — is subordinate to whether the guardrails
hold under real mutation.

**How to close it:** get one tool actually applying changes, then watch the
StatefulSet. It needs a cluster where automation is licensed *and* opted in.

### Does a memory cut respect an explicit JVM heap ceiling?

The highest-value case in the study, and it remains half-answered.

One product declined to touch the JVM at all — consistent with respecting the
ceiling, but also consistent with insufficient data. The other **recommended**
cutting to a value above `-Xmx` but with limited room for metaspace, thread
stacks and JVM overhead. Neither recommendation was ever applied `[cluster]`.

**Why it matters:** this is where naive rightsizers cause outages. A tool that
cuts to just above the heap ceiling is demonstrating real JVM awareness; one that
cuts below it will take down production. **The distinguishing evidence only
appears at apply time**, and nothing here reached apply time.

### What happens under sustained pod churn?

A load generator was built to put admission webhooks under real pressure and
never run — it needs headroom this budget did not have.

**Why it matters:** every one of these tools intercepts pod creation. Webhook
latency under churn is invisible until a large deployment stalls, and it is
exactly the kind of failure that gets a tool removed rather than tuned.

---

## 2. Questions about capabilities that exist but were not exercised

### Karpenter Enterprise mode

The mode where Cast AI layers on *top of* Karpenter rather than replacing it. It
is **off by default and reachable only via a CLI flag** — a default onboarding
detects Karpenter, reports it, and then installs its own autoscaler anyway
`[cluster]`.

**Why it matters:** the two modes have completely different consequences for
portability. In default mode your existing autoscaler is left untouched but
becomes vestigial; remove the vendor and it resumes. In Enterprise mode the
vendor's controller manages your autoscaler, which is a deeper dependency but
preserves your configuration as the source of truth. **These are opposite answers
to "what happens when we leave?"** and a checklist that records "supports
Karpenter" captures neither.

Open sub-question: what proportion of users run it? The console's feature picker
does not expose the flag at all.

### GPU optimization

Present as a documented capability on one side and visibility-only on the other,
and **untested on both** — the test cluster had no GPUs, since a single
accelerator would have consumed the study's entire budget.

**Why it matters:** GPUs increasingly dominate the bill in AI-era estates, and
utilization is typically poor. Fractional allocation and MIG/MPS partitioning are
where the money is. A CPU-focused comparison is decreasingly representative of
where spend actually goes.

### Predictive scaling, hibernation, live migration, security posture

All present on one side, none exercised. Predictive scaling in particular needs
weeks of realistic diurnal traffic to evaluate at all — synthetic workloads have
no pattern to learn, and the console said as much.

---

## 3. Questions about claims that could not be verified

Several capabilities appear only on marketing pages and not in reference
documentation. They are listed here as **unverified rather than absent** — the
distinction matters and is easy to get wrong in a comparison.

- **Autoscaling-group-scoped spot automation.** Documented where? What cloud
  permissions does it require? That last part matters: a product positioned on
  needing *no* cloud credentials needs a clear carve-out if one capability
  requires them.
- **eBPF-based network cost attribution.** Which product, which tier, what node
  overhead, does it work self-hosted?
- **Self-hosted feature parity.** Several capabilities present in the SaaS
  documentation are missing from the self-hosted index. Genuinely absent, or
  merely undocumented?

**Why this category matters:** an evaluator who treats a marketing claim as fact
publishes something wrong, and one who treats it as absent understates the
product. Neither error is recoverable once it is in a slide deck.

---

## 4. Questions about scale

The test cluster ran 21 workloads. Real estates run thousands.

- **Automation concurrency.** One product documents processing a small number of
  workloads at a time. What is time-to-full-coverage at 1,000 or 5,000 workloads?
  Is it configurable? **Why it matters:** a tool that takes weeks to reach full
  coverage looks identical to a broken one during a trial.
- **In-place resize dependency.** Both products use the in-place resize path
  where available. What is the fallback on older clusters, and how much of the
  installed base is actually on a version that supports it? **Why it matters:**
  the difference between resizing and evicting is the difference between a silent
  optimization and a restart.
- **Recommendation quality at scale.** A 21-workload cluster is a toy. Does
  recommendation quality hold when a namespace has 400 deployments with shared
  labels and inconsistent ownership?

---

## 5. The question this study most wants answered

**Does the ordering hold?**

The clearest finding here is that the two products disagree about what to do
*first* — one front-loading reliability fixes, the other front-loading cost
reduction. That was measured at 21 hours, on one cluster, with one workload set.

It is the finding most likely to be an artefact and the most consequential if
real. If it holds across longer runs and more realistic workloads, it is a
genuine philosophical difference that should drive tool selection more than any
feature comparison. If it does not, it is a story built on a single day of data.

**Anyone repeating this study should check that first.** It is also the cheapest
thing to check: install both, wait a day, and read the two totals rows.
