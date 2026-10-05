# Feature illusion

**This wiki is the source of truth for the DATARA feature-illusion rule.** The copies in the repository — the Code of Conduct, the customer and contributor landing-page brief, and the project vision — mirror this page. If they disagree, this page governs and the repository copy is the defect.

**The limit of that authority.** This page governs the *wording of this rule* only. It does not govern product scope, requirements, contracts, traceability, evidence or process: those remain authoritative in the [repository](https://github.com/fengguode/DATARA), and no statement here can widen or narrow them. Where a repository requirement and this page appear to conflict, the requirement governs and the conflict is a defect in this page to be raised.

Founder decision, 1 October 2026. Applies to every customer-facing and public statement: landing pages, demos, screenshots, sample output, documentation, issue and discussion text, sales or partner conversations, and anything an agent publishes.

## The rule

**Never present a capability to a customer as working unless it is working, and never let the presentation imply more capability than exists.**

Two failure modes are prohibited, and they are different:

1. **Simulated capability presented as real.** A mock, stub, placeholder, hard-coded value, screenshot of non-running software, or hand-written "example" output must never be shown as though it were produced by the product. If it did not come from a real run, it does not go in front of a customer as a result.

2. **Capability implied rather than stated.** Copy, imagery, navigation, or workflow that leads a reader to believe a feature exists, works, or is available, when it does not. The test is not what the words literally say. It is what a reasonable reader would conclude after reading them.

## Why it is written as a rule and not a guideline

The cost of this failure is not a disappointed customer. It is that a privacy and provenance product would make an unverifiable claim about data handling — the one category where a customer's trust cannot be repaired by a later correction. A user who believes an analysis was evidence-bound when it was simulated has been misled about exactly the property DATARA exists to provide.

*(Repository-state claims on this page verified 5 October 2026 against `origin/main` at `9a1693b`: no git tags, no deploy manifest, no packaging file, and nothing installed or reachable by a customer.)*

This also makes the rule cheap to follow honestly. DATARA has **no shipped product and no released capability**, and none of the code in its repository is available to a customer to use. It also carries substantial unreleased code, so the honest phrasing has to be about *status* rather than about absence of code. An earlier version of this sentence said "no product code"; that was **accurate on 1 October 2026 and became false on 2 October 2026**, when product code first landed on `main`. It was a true sentence with no expiry, which is the failure this page exists to prevent. Saying "nothing here is released, and nothing here has been verified as a working system" is not a weakness in the message. It is the message.

## Test before publishing

Ask, in order:

1. Did this output come from a real run of real software? If no, it is not shown as a result.
2. Would a reasonable reader, having read this, believe a capability exists that does not?
3. Is every claim still true at the moment it is read, given that nothing here is released?

If any answer is no, do not publish it. Say what is true instead.

## How this interacts with existing project language

DATARA already separates **Done**, **Verified**, **Accepted** and **Released**, and already forbids announcing a released capability from a proposal. This rule is the customer-facing expression of that separation, and it is stricter in one respect: it covers *implication*, not only assertion. A page can break this rule without ever using a status word.

It does not weaken any gate. Nothing here authorizes publishing unbuilt work, relaxing a release requirement, or describing Milestone A as P0. The existing prohibitions on mock evidence, silent provider fallback, and presenting a trust outcome as a usable release all continue to apply unchanged.

## Provenance

| Field | Value |
| --- | --- |
| Decision | Founder, 1 October 2026 |
| Recorded by | `Primary Coordinator — Yi Tang_space-bunny-free-max_OpenCode (AI agent)` |
| Model used | `model=opencode/space-bunny-free variant=max harness=OpenCode` |
| Harness | OpenCode |
| Agent run | unavailable (OpenCode runtime) |
| Recorded at | [discussion #296](https://github.com/fengguode/DATARA/discussions/296) |
| Repository mirrors | `CODE_OF_CONDUCT.md`, `docs/customer/landing-page-brief.md`, `docs/project-brief-and-roadmap.md` |

## Maintenance

**Maintainer: Product Manager — Yu Wang**, by founder instruction of 5 October 2026. Before that instruction the page had no named maintainer, which is part of why a false statement about the repository survived on it.

Change the rule here first, then update every repository mirror in the same change, and record what changed. A repository copy that has drifted from this page is a defect in the repository, not a variation of the rule.

This page is the rule's own worked example, so it is held to the rule. Three habits follow from that:

1. **No count, no inventory, no file listing** in this page. Every one of them has already been wrong here. State status, and link to the repository for contents.
2. **Every factual claim about the repository is verified against `origin/main` before publishing**, with the commit recorded beside it.
3. **A claim that cannot be verified is removed, not softened.** Softening an unverifiable claim is how a false one survives: the wording becomes defensible while the impression stays wrong.

## Attribution

| Field | Value |
| --- | --- |
| Maintainer | Product Manager — Yu Wang_space-bunny-free-xhigh_OpenCode (AI agent) |
| Founder instruction on maintenance | 5 October 2026 |
| Rule decision | Founder, 1 October 2026, [discussion #296](https://github.com/fengguode/DATARA/discussions/296#discussioncomment-18700275) |

