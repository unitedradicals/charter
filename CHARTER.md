# Charter

*v1.0, ratified by the founding members in December 2026 (see §8).*

## 1. Purpose

The Union is a worker-owned collective that proposes, builds, and sells software products and services, and distributes the resulting value to its members according to contribution. See the [Manifesto](MANIFESTO.md).

## 2. Membership

- **2.1 Eligibility.** Open to software professionals (engineers, designers, PMs, QA, DevOps, etc.) and to the people who help software find its market (business development, sales, marketing), with priority on those displaced by AI-driven layoffs.
- **2.2 Joining.** A candidate introduces themselves in the [Introductions](https://github.com/unitedradicals/charter/discussions/categories/introductions) discussion category (this is the official membership record, and the post's date counts as the join date), agrees to this Charter and the [Code of Conduct](CODE_OF_CONDUCT.md), and signs the Contributor Agreement (see [IP & licensing](docs/economics/ip-and-licensing.md)).
- **2.3 Member states.**
  - **Active** — has contributed in the last **90 days**. Counts toward quorum. Contributing means any accepted work for the Union: code, reviews, design, QA, operations, docs, sales, governance and community work.
  - **Dormant** — keeps membership and earned revenue rights; does not count toward quorum. Becomes Active again on any contribution.
- **2.4 Leaving.** Members may leave at any time. Revenue shares already earned remain theirs per the [economic model](docs/economics/model.md).
- **2.5 Removal.** For serious Code of Conduct violations, by a ⅔ vote of the Stewards Council, appealable to a full member vote.

## 3. Roles

| Role | Responsibility | How chosen |
|---|---|---|
| **Member** | Propose, back, vote, contribute | Joins per §2 |
| **Project Lead** | Owns delivery of one approved project; forms the team | The proposer, or if they pass, a backer confirmed by the backers (see [Team selection](docs/governance/team-selection.md)) |
| **Maintainer** | Owns code quality and technical decisions within a project | Appointed by Project Lead |
| **Stewards Council** | Runs the voting process, treasury, moderation, legal; reviews and approves Project Leads' team choices, re-estimates and points; does **not** decide what gets built | Elected by all members, **5 seats**, 6-month terms, max 2 consecutive |

The **first Stewards Council**, confirmed with the ratification (§8), is:

- Kalin (@kmuzdrakov)
- Teodora (@tpetrova9100)
- Andrey
- Silviya (@SilviyaPBrayanova)
- Georgi Velkov (@georgi-ve)

Their first term ends 6 months after this Charter takes effect, and counts toward the limit of 2 consecutive terms. After that, Stewards are elected per [Voting](docs/governance/voting.md).

## 4. Decision-making

- **4.1 What the community decides:** which proposals are funded/built, Charter amendments, Steward elections, revenue distribution rules, client contracts above **€25k** (see the [economic model](docs/economics/model.md)).
- **4.2 What teams decide:** architecture, tooling, task assignment, release timing — anything within an approved proposal's scope.
- **4.3 How votes work:** see [Voting](docs/governance/voting.md). Summary:
  - Every member has 1 base vote, plus contribution weight up to a **2× cap**.
  - Standard decisions: simple majority of weighted votes, with quorum.
  - Charter amendments and removal of Stewards: ⅔ majority.
- **4.4 Proposals:** follow the [Proposal lifecycle](docs/governance/proposal-lifecycle.md).

## 5. Transparency

All votes, proposals, treasury balances, revenue distributions, and reputation scores are visible to all members.

## 6. Treasury

Revenue is collected by the Union's legal entity and distributed per the [economic model](docs/economics/model.md). Stewards publish a treasury report every **month**.

## 7. Amendments

Any member may propose an amendment using the standard proposal process. Amendments require a ⅔ weighted majority and a quorum of **30% of Active members**.

## 8. Ratification

This Charter takes effect when approved by a simple majority of the votes cast by the **founding members**, with at least **5 votes in favour**. The founding members are everyone who has introduced themselves per §2.2 before the ratification vote opens. Until then, it serves as a working draft.

**Ratified:** the founding members approved this Charter on a call. The decision was recorded on **December 17, 2026**, and the Charter takes effect from that date.

**8.1 Transitional rule for tenders.** Until **January 31, 2027**, the Stewards Council may approve a bid in a public tender, and the contract if it's won, without the Standard vote that §4.1 requires for contracts above €25k. This covers bids with a submission deadline before that date. The Stewards decide by a simple majority, publish the decision and their reasons to all members before the bid is submitted, and report the outcome. Payouts follow the client work rules in [Payouts](docs/economics/payouts.md).
