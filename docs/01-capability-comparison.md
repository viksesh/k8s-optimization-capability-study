# Capability Comparison

**What each product does, what each capability is actually for, and why it
matters.** The middle column is the point — a feature name is not an argument,
and most comparison tables stop at the name.

Evidence marks are defined in the [README](../README.md#evidence-marks).

---

## 1. The free tiers are shaped differently, and that shapes evaluation

### PerfectScale `[pricing]`

| Tier | Price | What you get |
| --- | --- | --- |
| **Community** | Free for life, **≤300 monthly vCPU** | Unlimited clusters/nodes/pods, full visibility, risk detection, **recommendations**, 13-month retention. **No autonomous actions. No API access.** Plus the broader DoiT FinOps suite |
| **Advanced** | $2 / monthly vCPU | Adds **autonomous optimization actions**, 3-year retention |
| **Expert** | $4 / monthly vCPU (min 200) | Adds unlimited retention, unlimited spend ceiling |
| **Enterprise** | Custom | Platform-wide |

### Cast AI `[console]`

| Tier | Price | What you get |
| --- | --- | --- |
| **Free** | Free, **no vCPU cap, unlimited clusters** | **Cost monitoring, read-only.** Savings report and recommendations |
| **Premium** | Not published — contact only | Cluster optimization (node autoscaler), workload autoscaler, and everything in §2 |

Cast AI's onboarding dialog labels these explicitly: *Cost monitoring* `FREE`,
*Cluster optimization* `PREMIUM`, *Workload autoscaler* `PREMIUM`.

### Why the difference matters

They are not the same shape, and the difference is not about generosity:

- **PerfectScale's free tier is more capable** — full risk detection and
  rightsizing recommendations, not just cost display — **but capped at 300 vCPU.**
- **Cast AI's free tier is thinner but uncapped** — read-only monitoring across
  unlimited clusters of any size.

**Why this matters:** a large organisation can point Cast AI's free tier at its
entire estate and see real numbers before talking to anyone. The same
organisation exhausts PerfectScale's free ceiling almost immediately and has to
open a commercial conversation to keep looking. For anyone *evaluating* these
tools, that is the difference between forming your own view first and forming it
with a vendor in the room. It says nothing about product quality and a lot about
how each product gets adopted.

---

## 2. Capabilities Cast AI has that PerfectScale does not

### Node and infrastructure layer — all Premium

| Capability | What it does, and why it matters | PerfectScale | Evidence |
| --- | --- | --- | --- |
| **Autonomous node provisioning** | Chooses instance types, launches them, terminates them when idle. **Most Kubernetes waste is at the node layer, not the pod layer** — you buy whole instances and schedule fractions of them. Whoever controls provisioning owns the largest single savings lever, and becomes the hardest component to remove later | Recommends config to the autoscaler you already run | `[console]` |
| **Evictor** — bin-packing enforcement | Moves running pods off under-used nodes so those nodes can be terminated. **Rightsizing pods only creates space; something has to repack the cluster or the bill never moves.** Freed capacity otherwise stays spread across the same node count | Detects unevictable pods, cannot move them | `[component]` `castai-evictor` |
| **Pod Pinner** | Keeps pods off capacity that is about to disappear. The **reliability counterweight to aggressive eviction** — without it, consolidation and spot reclamation cause avoidable restarts | None | `[component]` `castai-pod-pinner` |
| **Spot automation + interruption handling** | Runs workloads on interruptible capacity and drains ahead of reclamation. **Spot is the largest single discount available; the hard part is not buying it, it is surviving interruption safely** | ASG-scoped spot automation `[unverified]`, not autoscaler-scoped | `[component]` `castai-spot-handler` |
| **Container Live Migration** | Moves a running pod between nodes preserving process state and TCP connections. **Consolidation normally costs restarts, so teams exclude stateful and latency-sensitive services from it entirely** — this removes that exclusion | None. Partly mitigated by in-place resize | `[component]` `castai-live-controller` |
| **Hibernation / schedules** | Scales a cluster to near-zero on a schedule. **Non-production clusters sit idle nights and weekends — roughly 70% of all hours.** Crude, and one of the largest easy wins in a dev estate | None | `[console]` |
| **Commitments + price adjustments** | Tracks reserved-capacity coverage and factors committed pricing into instance selection. **Without it, an optimizer can "save" money by migrating off capacity you already prepaid for** — raising net spend while reporting a win | Operates on billing exports; different surface | `[console]` |
| **Cloud VMs** | Optimizes compute outside the cluster boundary | Out of scope by design | `[console]` |
| **OMNI** | Spans a cluster across regions or clouds. Matters where **capacity is constrained rather than expensive** — increasingly the GPU situation | None | `[cli]` `--omni` |
| **Anywhere** — on-prem / hybrid | Extends to environments that are not a major cloud | Self-hosted edition exists; different thing | `[docs]` |
| **Karpenter Enterprise (KENT)** | Layers optimization *on top of* Karpenter rather than replacing it. **Exists so Karpenter users can adopt Cast AI without giving up their autoscaler.** Off by default and reachable only via a CLI flag — a default install leaves Karpenter untouched and installs no Kentroller `[cluster]` | N/A — never takes over the autoscaler | `[cli]` `--kent` |

### Workload layer

| Capability | What it does, and why it matters | PerfectScale | Evidence |
| --- | --- | --- | --- |
| **Horizontal (replica) autoscaling** | Adjusts how many replicas run, not just how big each is. **Vertical rightsizing cannot fix a service running ten replicas that needs three** — and replica count is where a lot of real waste hides | Recommends HPA thresholds, cannot apply them. [Full walkthrough](02-hpa-deep-dive.md) | `[console]` |
| **HPA ownership** | Takes write control of HorizontalPodAutoscalers. **A high `minReplicas` floor with a low trigger is common, invisible and expensive.** Real capability — and it means a third party is in the write path of an object your platform team believes it owns | Recommends only | `[cluster]` webhook on UPDATE + DELETE |
| **Predictive scaling** | Learns recurring patterns and scales *ahead* of demand. **Reactive autoscaling always lags the spike, so teams over-provision permanently to cover the lag.** Predicting the pattern removes the reason for that margin | None | `[console]` |
| **Custom metrics scaling** | Scales on queue depth or a business metric rather than CPU. **CPU is a poor proxy for load in queue-driven or IO-bound systems** — scaling on it either over-provisions or misses the spike | None | `[cluster]` CRD present |
| **Per-workload scaling policies** | Different aggressiveness per workload. **A single cluster-wide policy forces one risk appetite across everything** — a batch job should be cut hard and a payments service should not | Cluster-wide policy only | `[console]` |
| **Per-workload savings estimate** | Attaches money to each row. **Turns a list of recommendations into a prioritised worklist** — teams have limited change budget and need to know which five changes are worth it | Shows cost and waste, not per-change value | `[console]` |
| **Applied status per workload** | Shows what has actually been changed. **Closes the loop between recommendation and reality** | Global status only — see [product observations](03-product-observations.md) | `[console]` |
| **Visible JVM detection** | Tells you the tool knows this is a JVM. **A trust signal more than a feature: JVM memory is the classic place a naive rightsizer causes an outage**, so showing the detection is what earns permission to act | Detects it, never displays it | `[console]` |

### Adjacent surface

| Capability | What it does, and why it matters | PerfectScale | Evidence |
| --- | --- | --- | --- |
| **Security posture** | Runtime threat detection, image and config scanning. Consolidates agents, and widens the product beyond the cost budget | None — deliberate focus | `[component]` `castai-kvisor` |
| **Network intelligence** | Maps traffic and cost between workloads and zones. **Cross-zone transfer is a large, invisible line item no amount of pod rightsizing touches** | Claimed `[unverified]` | `[console]` |
| **Cluster score** | One composite efficiency number. **Executive-legible** — gives teams a target to move and leadership something to track | Risk counts, no composite | `[console]` |
| **Optimization constraints** | Declarative guardrails on what the optimizer may do. **This is the mechanism that makes autonomy acceptable at all** — without it, "let it change things automatically" is a non-starter in production | Policy customization; different model | `[console]` |
| **Automation event log** | Audit trail of automated changes. **When something breaks at 3am, "what did the optimizer do?" has to be answerable in seconds** — or autonomy gets switched off permanently | Audit API exists, licence-gated | `[console]` |
| **Policy assistant** | Generates scaling policies for review and one-click apply. **Attacks time-to-value: the real barrier to autonomy is not trust, it is that configuring policies is tedious work nobody schedules** | None | `[console]` |
| **GPU optimization** | Fractional GPU, MIG/MPS partitioning, GPU rightsizing. **GPUs dominate AI-era bills and utilization is typically poor** — one idle accelerator can outspend an entire CPU cluster | **Visibility only** `[docs]` | `[docs]`, GPU recommendation CRD present `[cluster]` |

---

## 3. Where they are closer than the feature lists suggest

Worth knowing before assuming a gap exists:

- **In-place rightsizing** — both do it, avoiding restarts on resize.
- **Ephemeral/CronJob workloads** — both cover them; both raised CPU on a
  short-lived batch job.
- **CPU throttling** — both detected it and both **raised** CPU. Genuine parity,
  and both got it right.
- **Self-optimization** — both rightsize their own agents.
- **Webhook failure policy** — both use `Ignore`, so a dead admission controller
  degrades to unmutated pod creation rather than blocking scheduling. This is the
  responsible choice and both made it.

---

## 4. Capabilities PerfectScale has that Cast AI does not

| Capability | What it does, and why it matters | Evidence |
| --- | --- | --- |
| **Autoscaler config recommendations** | Tells you how to improve the autoscaler you already run rather than replacing it. **Captures node-layer savings while leaving the load-bearing component under your control and portable** — the answer to "what happens when we leave?" | `[console]` correctly recommended `WhenEmpty → WhenEmptyOrUnderutilized`, though it caught 1 of 5 planted anti-patterns and is labelled Beta |
| **Bare Pod coverage** | Rightsizes pods with no owning controller. **Operators, one-off jobs and legacy deployments all create bare pods** — anything outside a tool's scope is waste that is permanently invisible rather than merely unaddressed | `[console]` present in one, absent from all 30 rows in the other |
| **Raising resources to fix risk** | Increases requests and limits when a workload is starved. **A tool that only cuts can never repair an under-provisioned workload** — and this reframes the product from cost-cutting to reliability engineering, which is what gets a platform team to grant write access | `[console]` raised a memory limit to end a crash loop; the other returned no recommendation while logging 493 OOMKills |
| **Unevictable pod surfacing** | Names the pods preventing consolidation. **Answers "why isn't bin-packing improving?"** — usually one annotation on one pod is holding a whole node | `[console]` dedicated view |
| **Zero cloud IAM** | Needs no cloud credentials at all — metrics and the Kubernetes API only. **Collapses the security review and removes the blast-radius question entirely.** Often decides whether an evaluation starts this quarter or next | `[cluster]` verified; the other requires a cross-account role with instance-launch and `iam:PassRole` |
| **Smaller cluster footprint** | Fewer roles, fewer webhooks, less resident overhead. **Every mutating webhook is a cluster-wide failure domain on the pod-creation path, and overhead requests directly offset the savings you bought the tool for** | `[cluster]` 4 vs 20 ClusterRoles; 1 vs 6 mutating webhooks; 990m/1204Mi vs 2077m/4860Mi requested |
| **Leaves managed components alone** | Does not modify cloud-managed DaemonSets. **A mutated managed addon can be silently reverted by a cluster upgrade** and complicates support | `[cluster]` the other patches the CNI DaemonSet |
| **Read-only mode with no mutating webhook** | Can be installed beside an incumbent with no admission-path conflict. **Enables genuine side-by-side evaluation without removing anything first** | `[cluster]` |
| **Broader FinOps platform** | Cost attribution, anomaly detection, budgets and multicloud reporting beyond Kubernetes. **Kubernetes is one line on a cloud bill** — relevant if the mandate is FinOps rather than Kubernetes specifically | `[pricing]` included from the free tier |

---

## 5. How to read all this

**They are optimizing for different things, and the feature counts obscure it.**

Cast AI is building an integrated system that owns node provisioning, replica
counts, spot, and increasingly security and networking. The capabilities reinforce
each other — Evictor, Pod Pinner, Live Migration and spot handling only make
sense together, because each exists to make the previous one safe. Read as a
checklist that is four items; read as a chain it is one argument for owning the
node layer end to end.

PerfectScale is building an advisory layer that improves what you already run and
touches as little as possible. That produces a materially smaller footprint, no
cloud credentials, and portability — and it means the largest savings lever, node
provisioning, stays your problem.

**Neither is strictly better. The choice is mostly about how much of your
infrastructure you want a vendor inside**, and there is a defensible answer in
both directions depending on team size, risk appetite and how much of the bill is
Kubernetes.

One thing that is not a matter of taste: **the tool that only reduces cannot fix
a workload that is too small.** That showed up in a single measured case here,
and it is worth testing yourself against your own broken workload before choosing.
