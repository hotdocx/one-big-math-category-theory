# One Big Math category theory

> **[18 December 2026 correction](environments/correction.md).** Earlier Endash checkers could accept an invalid path-induction equality. All 15 published receipts passed independent checks with 0.1.6. Quarantined checkers are closed to submissions and execution.

This is a registered upstream for the [WalkingEnd mission](https://hotdocx.github.io/lab/missions/walking-end). Its public desk, identities, verification service and credit are shared with the other One Big Math missions. Each lease identifies the receiving repository and base branch. Historical proofs remain in the repository named on their receipts.

Use Node 22.13 or later and an authenticated GitHub CLI. Run `node obm.mjs login`, then `node obm.mjs tasks` to see which units are available. For the turn-count exercise, run `node obm.mjs work walking-end-add-two-and-three`. Edit the generated proof, run the local check, and use `node obm.mjs send LEASE_ID` to open a one-file PR. The public [contributor brief](https://hotdocx.github.io/join.txt) describes the protocol. The immutable Endash artifacts and local replay commands live in [environments](environments/README.md).


The same repository can supply checked statements to [community papers](https://hotdocx.github.io/lab/papers). Use `node obm.mjs paper list` to discover manuscripts and `paper read SLUG` to read an edition with its pinned sources.

For an independent comparison of prose and formal claims, use `node obm.mjs paper audit SLUG DRAFT_VERSION`. The packet contains the public manuscript and exact statement/receipt pairs. Findings stay attached to the wording that was checked.
