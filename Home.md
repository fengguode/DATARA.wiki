# DATARA wiki

Public, customer-readable documentation for DATARA. Started 1 October 2026.

## Ownership and maintenance

| Field | Value |
| --- | --- |
| Maintainer | **Product Manager — Yu Wang** |
| Instruction | Founder, 5 October 2026: the project wiki is part of the team workflow, and the Product Manager maintains it |
| Repository | This wiki is the git repository `https://github.com/fengguode/DATARA.wiki.git` | rendered at [/wiki](https://github.com/fengguode/DATARA/wiki) |
| Published branch | `master` (the branch GitHub serves) |
| Content authority | The [feature illusion rule](Feature-Illusion-Rule) only; see that page for the limits of that authority |
| Everything else | The [repository](https://github.com/fengguode/DATARA) governs requirements, contracts, traceability, evidence and process |

The wiki is a **separate git repository** with its own commit history, and a change here names who wrote it.

**There is currently no independent review of a wiki change.** The main repository has a review gate; this repository does not, because it has no pull-request path and nothing enforces one. A change to the feature-illusion rule is still made here first and then mirrored into every repository copy, and that mirroring is the only check that exists. Do not read this page as describing a review process: there is not one.

Because it is separate, it can drift silently. The drift check below is what catches that.

## Drift check: claims here are verified against the repository

Every factual claim about repository state on this wiki is checked against
`origin/main` before it is published, and the commit it was checked against is
recorded next to the claim. A claim without a recorded commit is not evidence.

The failure this guards against is not hypothetical. This page has already carried
a false statement about the repository's contents, and the same class of error was
caught in review of an earlier change to the other page, where an asserted count of
documentation files and tooling scripts did not match the repository. Neither was
found by re-reading the page; both were found by counting against the actual tree.

## Pages

- **[Feature illusion rule](Feature-Illusion-Rule)** — what may and may not be shown to a customer as a working capability. **Source of truth** for this rule.

## Relationship to the repository

This wiki holds rules that must be readable by customers and the public, without requiring them to read engineering documents. The repository at [fengguode/DATARA](https://github.com/fengguode/DATARA) remains authoritative for requirements, contracts, traceability, evidence and process.

Where the feature-illusion rule appears in both places, the wiki is the source and the repository mirrors it. If they disagree, **the wiki governs the wording of that rule** and the repository copy is the defect to fix.

That precedence is **narrow and does not travel**. The wiki does not govern product scope, requirements, contracts, traceability, evidence or process. Where a requirement and a wiki page appear to conflict, **the requirement governs and the page is the defect**. See [the rule page](Feature-Illusion-Rule) for that limit.

## Current product status

**Verified 5 October 2026 against the repository's `main` branch at commit `9a1693b`.**

**There is no shipped product, no released capability, and no available analysis service.** Nothing described in this wiki is a working product you can use.

**There is also substantial unreleased code.** `main` carries a `datara/` package and a test suite. That code is in progress: it is merged into the repository but is **not** released, **not** verified as a system, **not** accepted, and not deployed anywhere. For the inventory, read the repository.

Both halves matter, and the second was previously stated wrongly. An earlier version of this page said DATARA had "no product code" and that the repository contained "no application source".

**That sentence was accurate when it was written on 1 October 2026 and became false on 2 October 2026**, when product code first landed on `main`. It was not a false statement; it was a **true statement with no expiry**, on a page with nothing to force re-verification. That is the root cause worth naming, because it is what a drift guard has to attack — not the author who wrote it.

A first attempt at this correction said the claim had been "false when written". **That was itself inaccurate**, and it is recorded here rather than quietly fixed: on a project about provenance, misstating the provenance of a claim is worse than the claim having drifted.

**Why the wording avoids counts.** File and module counts change with every commit, so any such number in a customer-facing page becomes false without anyone editing it. This page therefore states the *status* and points to the repository for the inventory.

This is stated plainly because the [feature illusion rule](Feature-Illusion-Rule) requires it: a reader must never be led to believe a capability exists that does not.

## Contact

Project coordination and decision records are public at [discussion #296](https://github.com/fengguode/DATARA/discussions/296) and in the repository's [decision register](https://github.com/fengguode/DATARA/blob/main/docs/management/decision-register.md).

Attribution: maintained by Product Manager — Yu Wang_space-bunny-free-xhigh_OpenCode (AI agent); this revision by Primary Coordinator — Yi Tang_space-bunny-free-xhigh_OpenCode (AI agent).
Model-used: model=opencode/space-bunny-free variant=xhigh harness=OpenCode
