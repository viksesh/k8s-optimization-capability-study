# Kubernetes Optimization: A Hands-On Capability Study

**PerfectScale and Cast AI, installed side by side on identical EKS clusters and
measured — not compared from their documentation.**

Two EKS 1.36 clusters, built identical, running the same deliberately mis-sized
workloads. One vendor each. Every claim below carries the evidence that produced
it and a mark saying how strong that evidence is.

This exists because **feature comparisons written from vendor documentation are
usually wrong**, and because the interesting differences between these products
are not in the feature lists — they are in what each tool does when you point it
at a workload that is genuinely broken.

---

## Read this first

Three honest caveats, because they bound everything here:

1. **This measures recommendation quality, not applied outcomes.** At the time
   of writing, neither tool had changed a single workload spec — one was gated on
   an entitlement, the other had no workloads opted in. Every guardrail behaviour
   that requires a tool to actually *act* is therefore untested.
2. **The arms are not symmetric at the node layer**, deliberately. Cast AI was
   run in its default mode, where it supersedes the cluster autoscaler;
   PerfectScale recommends changes to the one you already run. Workload-level
   findings compare cleanly. Node-level cost numbers do not.
3. **Cast AI has capabilities this study did not exercise** — Karpenter
   Enterprise mode, GPU optimization, predictive scaling and hibernation among
   them. Their absence from the findings is a limit of the study, not of the
   product.

Nothing here is derived from confidential material. Sources are the vendors'
public documentation, their consoles, and the clusters themselves.

---

## Contents

| Document | What it answers |
| --- | --- |
| [Methodology](METHODOLOGY.md) | How this was built and how to reproduce it |
| [Capability comparison](docs/01-capability-comparison.md) | What each product does, **what each capability is for, and why it matters** |
| [HPA: a worked example](docs/02-hpa-deep-dive.md) | One capability traced end to end, because it shows how different "supports HPAs" can mean |
| [Product observations](docs/03-product-observations.md) | Specific, evidenced improvement opportunities found by using the product |
| [Open questions](docs/04-open-questions.md) | What this study could not answer, and why each question matters |

---

## Evidence marks

Used throughout. The point is that you can tell a measurement from a claim.

| Mark | Meaning |
| --- | --- |
| `[cluster]` | Observed directly on a running cluster |
| `[console]` | Seen in the vendor's own UI |
| `[component]` | A workload actually running in the cluster |
| `[cli]` | A documented CLI flag |
| `[docs]` | Vendor documentation |
| `[pricing]` | Vendor pricing page — tier claims move, re-check before relying |
| `[unverified]` | Claimed but not confirmed. Treat as a lead |

---

## The three findings that matter most

**Both products detect a broken workload. Only one proposed fixing it.** Against
a container deliberately capped below the memory it needs, PerfectScale raised
the limit — a change that costs money and fixes a crash loop. Cast AI's workload
autoscaler returned no recommendation, while its own dashboard counted 493
OOMKill events. A tool oriented on reduction cannot repair an under-provisioned
workload, and most of them are oriented on reduction.

**Timing changes the answer.** At 21 hours, PerfectScale advertised 92% potential
savings and had recommended none of it; Cast AI advertised 26% and had itemised
all of it. Same cluster, same workloads, opposite priorities — one front-loads
reliability fixes, the other front-loads cost. **Anyone benchmarking these tools
over a day or two is measuring their own timing, not the products.**

**Observation is not free.** On identical clusters with identical workloads, the
two vendor stacks requested very different amounts of capacity, and the larger
one caused an additional node to be provisioned before either tool had saved
anything. Overhead is a line item, not a footnote.

---

## Why the workloads look strange

The test workloads are wrong on purpose. Each isolates one behaviour:
over-requested by a wide margin, deliberately OOMKilling, CPU-throttled, behind a
badly-tuned HPA, protected by a `maxUnavailable: 0` PodDisruptionBudget, a JVM
with an explicit heap ceiling, an injected sidecar, short-lived CronJob pods, and
a pod annotated so it cannot be evicted.

You cannot tell a good optimizer from a bad one on a healthy cluster. Everything
looks fine, and every tool agrees. The differences only appear when something is
already broken — which is also when they matter.

---

*Independent evaluation. Not affiliated with, endorsed by, or sponsored by either
vendor. Findings are point-in-time against actively developing products; both
change frequently, so re-verify before relying on anything here.*
