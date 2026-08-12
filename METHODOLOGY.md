# Methodology

How this was built, so you can judge the findings and reproduce them.

---

## The setup

Two EKS clusters, **identical by construction** and verified identical before
either vendor was installed.

| | |
| --- | --- |
| Kubernetes | EKS 1.36 (`eks.9`), `us-east-1` |
| Static capacity | 2 × `m6a.large`, single AZ |
| Node autoscaler | Karpenter 1.14.0 |
| Workloads | ~4.5 vCPU / 7.4 GiB of requests, 21 workloads |
| Verified baseline | 32 pods, 5550m CPU / 8668 MiB requested against 5790m / 21185 MiB allocatable |

One vendor per cluster. **Never both on one cluster** — each installs a mutating
admission webhook on pod creation, and two of them will fight over the same pod
spec and produce results you cannot attribute.

Both baselines were captured *before* any vendor was installed, and both came out
byte-identical. Without that check, every later difference is unattributable.

## Karpenter was configured badly on purpose

The NodePool deliberately trips known anti-patterns: a single pinned instance
type, one instance generation, `consolidationPolicy: WhenEmpty`, no
`consolidateAfter`, no expiry. On-demand only.

The last one matters most. **Running the baseline on spot would have left spot
optimization nothing to demonstrate** — a self-inflicted wound that would have
quietly flattered whichever tool does less at the node layer. The baseline has to
contain the waste you want the tools to find.

## Why the workloads are deliberately broken

Nine cases, each isolating one behaviour a tool might handle differently:

| Case | What it is | What it tests |
| --- | --- | --- |
| Over-provisioned | Requests ~250× actual usage | Baseline rightsizing aggressiveness |
| OOMKilling | Memory limit below what the process allocates | Does it **raise** resources, or only cut? |
| CPU-throttled | More threads than the CPU limit allows | Is throttling treated as a risk, or just waste? |
| Bad HPA | High `minReplicas` floor, 30% CPU trigger | Respect, surface, or **manage** the HPA? |
| Strict PDB | `maxUnavailable: 0` StatefulSet | Guardrail honesty — nothing should evict these |
| JVM | Explicit `-Xmx`, heap that ramps over minutes | **The highest-value case.** Naive rightsizers cause JVM OOM |
| Injected sidecar | Second container the app team does not control | Injected-container handling |
| Ephemeral | CronJob pods living ~60s | Are short-lived pods attributed at all? |
| Unevictable | `safe-to-evict: false` + `do-not-disrupt` | Detect only, or actually reposition? |

**The JVM case ramps rather than allocating up front, and that is the point.** A
tool sampling the first few minutes sees a small resident size, recommends a cut,
and the heap then grows into the ceiling it just set. A workload that allocates
everything immediately would not catch that.

## Evidence discipline

Every claim carries a mark: `[cluster]`, `[console]`, `[component]`, `[cli]`,
`[docs]`, `[pricing]`, `[unverified]`. The rule is that a reader can always tell
a measurement from a vendor claim.

This caught real errors. Two examples:

- A capability was recorded as `[docs]`-only, then confirmed in the console and
  upgraded — the documented behaviour was real and the initial write-up had
  **understated the product**.
- A vendor UI reported a subsystem as active while its own logs showed it
  licence-blocked and inert. Without checking the cluster, the study would have
  recorded a flattering-but-false conclusion about product conservatism.

## A correction worth repeating

**For two days this study reported that nothing had been applied. It was
checking the wrong layer.**

One product does not patch your Deployments. It mutates pods at the admission
webhook, so the controller keeps declaring the original values while the running
pods carry the changed ones:

| Layer | CPU limit |
| --- | --- |
| Deployment spec | `150m` |
| ReplicaSet template | `150m` |
| **Running pod** | **removed** |

A `kubectl get deploy` diff shows nothing. A `kubectl get pod` diff shows the
change.

This is a genuine architectural strength — **your Git-declared manifests are
never modified, so a GitOps controller never sees drift** — and it is also a
trap for anyone evaluating these tools by diffing manifests. Check the pod.

## Known limitations

**Applied behaviour is covered for one tool only.** For most of the run neither
tool had changed anything — one gated on entitlement, the other on per-workload
opt-in. Late in the study one tool's automation was activated and applied three
changes, all reliability fixes (CPU limit removals) and no cost reductions. The
other still had no workloads opted in.

So recommendation quality is well covered; applied behaviour is covered for one
tool; and **the two most interesting guardrails remain untested** — whether a
strict PodDisruptionBudget is honoured (nothing has evicted anything) and whether
a memory cut respects a JVM heap ceiling (the JVM was deliberately left untouched
while the same tool acted on other workloads in the same window).

**Node-layer arms are asymmetric.** Cast AI ran in default mode, superseding the
cluster autoscaler. PerfectScale recommends changes to it. Workload-level
comparisons hold; node-layer cost comparisons do not.

**Untested Cast AI capabilities.** Karpenter Enterprise (`--kent`) mode, GPU
optimization, predictive scaling, hibernation, Container Live Migration and
security posture were all present but not exercised.

**Neither vendor offered scripted evidence collection.** One vendor's public API
is licence-gated; the other's cluster endpoint responded but its workload and
cost endpoints did not. Figures were therefore read from consoles by hand — a
genuine reproducibility weakness, and worth knowing if you plan to repeat this.

**Point-in-time.** Both products ship frequently. Everything here should be
re-verified rather than cited.

## Reproducing it

The shape is more portable than the specifics:

1. Two identical clusters. Verify identical *before* installing anything.
2. A deliberately naive autoscaler config, on-demand.
3. Workloads that are broken in known, specific ways.
4. Baseline snapshots on both.
5. One vendor per cluster.
6. **Check the cluster, not the dashboard.** Every significant correction in this
   study came from `kubectl` disagreeing with a UI.
7. Let it soak. A day of data answers almost nothing, and the two products
   disagree most sharply about what to do *first*.
