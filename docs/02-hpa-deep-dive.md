# HPA: One Capability, Traced End to End

Both products "support HPAs." They mean very different things by it, and the
difference is only visible if you look at what each one can actually *do* to the
object.

This is here as a worked example of why feature-list comparisons mislead — and
because horizontal scaling is where a lot of real waste lives.

---

## The test

An intentionally bad HPA, identical on both clusters:

```yaml
minReplicas: 3            # floor above real demand — the waste lives here
maxReplicas: 10
averageUtilization: 30    # trigger low enough to keep over-scaling
```

A floor of 3 on a workload that needs 1, and a 30% CPU trigger that scales out
long before the pods are busy. This is a common real-world shape: someone set it
once during an incident and nobody revisited it.

---

## Four levels of "supporting HPAs"

| Level | PerfectScale | Cast AI |
| --- | --- | --- |
| **Detect** a bad configuration | ✅ | ✅ |
| **Recommend** a better value | ✅ | ✅ |
| **Apply** the change | ❌ | ✅ |
| **Predict** demand and scale ahead | ❌ | ✅ claimed |

Both clear the first two. **The real gap is applying and predicting — not
detecting or recommending**, which is a much narrower and more interesting
difference than "one does HPAs and one doesn't."

---

## What PerfectScale does

Flags the workload and, on hover, gives a directional recommendation. Verbatim
from the console `[console]`:

> *"Significant potential waste detected. Consider increasing the HPA trigger
> threshold above 80%."*

That is a real recommendation, not a warning icon — it names the problem, the
direction, and a target value. Against a 30% trigger it is also correct.

**But it is advice to a human.** There is no CRD, no controller, and no webhook
anywhere near HorizontalPodAutoscalers in the install `[cluster]`. Nothing in the
product can change `minReplicas`, `maxReplicas`, or the trigger. You read the
tooltip and go edit YAML.

**Why that is a defensible position:** the HPA is often the most
incident-sensitive object a platform team owns. Advising on it and leaving the
change to a human who understands the traffic is a legitimate design choice, not
merely a missing feature.

**Why it still costs something:** a recommendation nobody applies saves nothing,
and this one is behind a hover, on an icon, in a secondary tab. Nothing on the
main recommendations view hints it exists.

## What Cast AI does

Three mechanisms, all verified on the cluster:

**1. A CRD that models horizontal scaling natively.** The recommendation CRD's
schema includes `hpa`, `min`, `max`, `minReplicas`, `maxReplicas`, `replicas`
`[cluster]`. Recommendations live *in your cluster as objects a controller can
act on*, not as UI text.

**2. A webhook that guards ownership.** It intercepts **`UPDATE` and `DELETE`**
on `horizontalpodautoscalers`, cluster-wide, with no object selector `[cluster]`.

**3. A rollout strategy per recommendation.** Live objects carry
`rolloutBehavior: {preferOneByOne: true}` `[cluster]` — a considered apply
strategy rather than a blunt patch.

### The detail worth noticing

**The webhook intercepts UPDATE and DELETE — not CREATE.** Cast AI is not
creating HPAs for you. It is guarding ones that already exist.

"Ownership" is literal: once it manages a workload horizontally, that webhook
sits between your platform team and their own HPA object, cluster-wide. If
someone edits or deletes it, Cast AI is in the path.

That is a genuine capability — replica count is real waste and something has to
fix it. It is also a real change to who controls a load-bearing object, and it is
worth deciding deliberately rather than discovering later.

---

## What this study could **not** determine

Honest limits:

- **Neither tool had modified either HPA.** Both were still `min=3 max=10
  target=30%` with no vendor annotations `[cluster]` — nothing was opted in on
  either side. Cast AI's HPA management is verified as **present and wired, not
  verified as working.**
- **Predictive scaling was never exercised.** The console reported *"no
  predictable workloads detected"* — unsurprising, since the test workloads have
  no diurnal pattern to learn. Testing it properly needs weeks of realistic
  traffic, which this study did not have.
- **No recommendation ever populated the HPA fields.** The only live
  recommendation objects covered CPU and memory. The schema supports horizontal;
  nothing here exercised it.

---

## The transferable lesson

"Supports HPAs" spans a range from *displays a warning* to *holds write access to
the object cluster-wide*. Those are not the same product decision and they carry
different operational consequences.

When evaluating any tool in this category, the useful question is not **"does it
support X?"** but **"what is it allowed to change, and who finds out when it
does?"** That question separates these two products far more cleanly than any
feature list.
