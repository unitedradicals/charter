# Team selection

*v0.1 proposal, for discussion. Values marked **[placeholder]** are set by vote. It builds on the [Proposal lifecycle](proposal-lifecycle.md) and on the points system proposed in [Payouts (PR #13)](https://github.com/unitedradicals/charter/pull/13).*

This proposal answers one question: **who works on a project, and what happens when someone has to step away.**

## In short
- **Whoever proposes an idea has the first right to lead it.** They become the project's Project Lead (the product owner) if they want the role.
- **The Lead chooses the team.**
- **Each team member estimates their tasks and commits to a weekly amount of time**, in hours or points.
- **If a member can no longer give their time**, because they're needed elsewhere or found another job, the rest of the team decides how to go on: split the member's work among themselves, or bring someone new in.
- **Either way, the payout follows the points.** Everyone is paid by the payouts formula for the tasks they did, including the member who left.

```mermaid
flowchart LR
    I[Member proposes an idea] --> L[Proposer becomes<br/>Project Lead]
    L --> T[Lead chooses<br/>the team]
    T --> C[Members estimate tasks<br/>and commit weekly time]
    C --> B[Building]
    B -. member steps away .-> D{Remaining team decides}
    D -->|split the work| B
    D -->|bring someone in| T
```

## 1. The proposer leads
The member who opens a proposal has the **first right to become its Project Lead**. They can take it or pass it on. If they pass, a backer can volunteer, and the backers confirm the Lead, as they do today.

Why: the person who saw the problem and wrote the proposal usually knows best what to build. They shouldn't have to win an election to work on their own idea.

## 2. The Lead chooses the team
The Lead invites members onto the team and decides who joins. The team must cover the roles and skills in the proposal.

- The team is **published** at the Planning stage, with each member's role and commitment, as the payouts proposal already requires.
- The [backers](proposal-lifecycle.md#2-backed) pledged hours to get the idea to a vote, so the Lead invites them first.
- Members can still ask to join a project. The Lead decides.
- The limit of **2 concurrent projects [placeholder]** per member still applies.

## 3. Estimates and commitment
Before work starts, each team member:
1. **Estimates their tasks in points**, as set out in the payouts proposal. The estimates are public.
2. **Commits to a weekly amount of time** on the project, in hours or points per week, e.g. "10 hours a week" or "8 points a week". A daily amount is fine too, if the team prefers.

The commitments go into the project plan next to the estimate. That way the plan shows both what the project needs and how fast the team can deliver it. A member can change their commitment by telling the team ahead of time. It's then updated in the plan.

## 4. When a member steps away
People's lives change. Someone gets pulled onto another Union project, finds a job or simply runs out of time. When that happens:

1. **The member tells the team** as early as they can, and hands over their open tasks: where the work stands, what's left and anything the next person needs to know.
2. **The rest of the team decides how to go on.** There are two options:
   - **Split the work.** The remaining members take over the open tasks among themselves.
   - **Bring someone in.** The team invites a new member to take over the open tasks and the commitment.
3. **The plan is updated.** The new owners of each task and any changes to commitments or the timeline are published.

If the remaining commitments can't cover the plan, the team cuts scope or moves milestones out. If that pushes accepted points more than **25% [placeholder]** over the estimate, the backers re-confirm, as in the payouts proposal.

## 5. How the payout works
Nothing changes in the payouts formula. **Everyone is paid for the points they earned, whoever is on the team now.**

- **Accepted tasks stay with whoever did them.** A member who leaves keeps those points, and with them their contributor share in the product, as in the payouts proposal ("earned stays earned", [Charter](../../CHARTER.md) 2.4).
- **Open tasks go to whoever finishes them.** The points for a task are earned when it's accepted, by the person who completed it.
- **Half-done tasks are split.** If the leaving member did part of a task, the team agrees how to split its points between them and the person who finishes it, e.g. 40/60. The split is logged with a reason **before the task is accepted**, like a re-estimate. It isn't renegotiated afterwards.

### Example
Ana, Boris and Vera build a product. Vera finds a full-time job halfway through and steps away.

| Task | Estimate | Status when Vera leaves | Who finishes | Points |
|---|---:|---|---|---|
| Signup flow | 20 | Accepted, by Vera | — | Vera 20 |
| Billing integration | 40 | Half done, by Vera | Boris | Vera 20, Boris 20 (split logged before acceptance) |
| Admin dashboard | 30 | Not started | Ana | Ana 30 |

Vera keeps 40 points on the product and keeps earning a contributor share for as long as it sells. Ana and Boris took over the rest of Vera's work, so they earn the points for it.

## If adopted, this changes
- **[Charter](../../CHARTER.md) §3, Project Lead:** "How chosen" changes from "Elected by that project's backers" to "The proposer, or if they pass, a backer confirmed by the backers". The responsibility "forms the team" stays.
- **[Proposal lifecycle](proposal-lifecycle.md):**
  - Stage 2: "The author (or a backer) volunteers as prospective Project Lead" becomes "The author has the first right to be Project Lead. If they pass, a backer volunteers".
  - Stage 4: "Backers confirm the Project Lead" applies only when the author passes.
  - Stage 5: the plan lists each team member's weekly commitment.
  - Stage 6: "Members can join an active project by agreement with the Lead" stays. Section 4 here is added for members who step away.

## Open for discussion
These are open questions, not part of the rules above. Please comment:
- **Backers and the team.** Backers pledge real hours to get an idea to a vote. Can the Lead leave a backer off the team, and if so, should they say why?
- **Checks on the Lead.** The Lead picks the team and, under the payouts proposal, re-estimates tasks and approves points. Is that too much in one person's hands? Should the team or the Stewards be able to review it?
- **If the Lead steps away.** Does the team pick a new Lead from among themselves, or do the backers confirm one?
- **How the team decides.** Is it a simple majority of the remaining members? Who breaks a tie?
- **Who can be brought in.** Only Union members, or outside contractors too? Paying an outsider is an expense, so that would wait for the expenses proposal.
- **Missed commitments.** If a member keeps missing their commitment without a word, e.g. for **3 weeks [placeholder]**, should the team treat it as stepping away?
- **Notice.** Should members give a minimum notice before stepping away, e.g. **2 weeks [placeholder]**?
