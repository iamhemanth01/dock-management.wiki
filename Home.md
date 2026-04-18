# How the Dock Scheduler Works — One-Pager for Business

**What it does:** Given a list of trucks expected during a day and a set of dock doors, it decides which truck goes to which dock at which time — automatically, in seconds — and adjusts when reality shifts.

---

## At a glance: the algorithm

| | |
|---|---|
| **Name** | Greedy constructive scheduler with weighted multi-criteria scoring, paired with a local-repair rescheduler for live disruptions |
| **Inputs** | Truck appointments, dock doors, warehouse operating calendar, policy weights |
| **Outputs** | A complete day schedule (truck → dock → time), a list of anything that couldn't fit, and a timestamped event log of every decision |
| **Core moves** | 1) **Greedy construction** — place the most urgent job first, keep going one job at a time. 2) **Weighted scoring** — every viable slot is graded against seven business criteria. 3) **Local repair** — on an ETA change, reshuffle only the affected slot and its immediate neighbours; leave the rest of the day untouched |
| **Results** | Full-day schedules produced in seconds on a single CPU. Deterministic (same inputs → same plan). Every assignment explainable (score, alternatives considered, reason). Infeasible jobs are surfaced explicitly for human review rather than silently dropped |

---

## The four-step decision, for every truck

```
  1. Sort              2. Filter             3. Score              4. Assign
  most urgent      only doors that        weigh seven           pick the best,
     first          actually fit           trade-offs          publish the slot
```

1. **Sort by urgency** — Trucks with the tightest delivery windows and highest priority go first. This protects SLAs on the most time-sensitive freight.
2. **Filter for fit** — A door is only considered if it physically and operationally supports the truck: right direction (inbound vs outbound), size, cold-chain capability, hazmat certification, and actually open during the requested window.
3. **Score the trade-offs** — Every qualifying door/time gets a score based on seven factors (listed below). Lower score = better fit for the business.
4. **Assign** — The best scoring slot wins. If nothing fits, the truck is flagged for human review rather than being forced into a bad slot.

---

## The seven trade-offs the scheduler weighs

| Factor | What it protects |
|---|---|
| **Lateness risk** | Avoids slotting late in the window where any delay causes SLA breach |
| **Truck waiting time** | Minimises driver idle time → reduces detention-fee exposure |
| **Preferred door group** | Keeps vehicles at their usual zones (e.g., cold-chain trucks at cold docks) |
| **Gap fragmentation** | Avoids leaving small, unusable gaps that waste dock capacity |
| **Overflow doors** | Saves flexible docks for exceptions; sends routine jobs to dedicated ones |
| **Staging-lane load** | Spreads work so one staging area isn't overwhelmed |
| **Adjacent-dock activity** | Reduces congestion next to active inbound operations |

Each factor has a weight that business can tune. For example, turning up *lateness risk* makes the scheduler more aggressive about on-time commitments.

---

## How long will a truck take?

Estimated automatically: **base time + pallet count × per-pallet time**, then multiplied for cargo type (frozen, hazmat) and handling complexity. A 15-minute buffer is added before and after for turnaround. Every number is configurable per warehouse.

---

## Handling disruptions — the ETA update flow

When a truck's ETA changes mid-day, the scheduler does the **minimum disruption** possible:

1. If the existing slot still works → leave it alone.
2. If it doesn't → only the affected slot and its immediate neighbours get reshuffled. Other bookings stay put.
3. If no repair is possible → the driver is flagged for supervisor review with up to three suggested alternative slots.
4. If total wait would exceed 2 hours (industry detention threshold) → a detention-risk alert is raised.

---

## What the business controls

- **Weights** for each of the seven factors — emphasise what matters this quarter.
- **Operating hours** per warehouse, per day of week.
- **Priority levels** on individual jobs — a high-priority shipment can override normal sorting.
- **Locked slots** — a supervisor can pin a booking and it is never auto-moved.
- **Blocked periods** — maintenance windows or holidays are respected by construction.

---

## What stays audit-ready

Every decision — what was scheduled, what was skipped, what was rescheduled, why — is recorded as a timestamped event. This creates a full trail for compliance, SLA reporting, and post-mortem analysis.

---

## Why this approach

- **Fast and predictable** — seconds to schedule a full day; the same inputs always produce the same answer.
- **Explainable** — for any slot, the scheduler can tell you *why* it was chosen and what the alternatives were.
- **Human-in-the-loop by design** — when the algorithm can't find a safe answer, it escalates rather than guesses.
- **Tunable, not rewritten** — business priorities change via weights and policies, not by engineering changes.
