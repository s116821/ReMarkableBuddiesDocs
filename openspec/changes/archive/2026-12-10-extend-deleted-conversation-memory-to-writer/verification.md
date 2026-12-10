## Verification

[Buddy #435](https://github.com/s116821/ReMarkableBuddies/pull/435) at `7e4cc5b565d781aee2781bdbefab0afb01a4d94d` passed the [hosted Rust tests](https://github.com/s116821/ReMarkableBuddies/actions/runs/48562581139/job/149208742381). The configured Writer subprocess sent direct and source-only facts while the original backend root and binding remained live. After the ordinary Ledger tombstoned them, fresh Generate and Refine model inputs omitted those facts and included an independent fact with the same claim. The original fact records remained inspectable.

Whole-notebook Generate and Refine use the same [ordinary memory snapshot](https://github.com/s116821/ReMarkableBuddies/blob/7e4cc5b565d781aee2781bdbefab0afb01a4d94d/src/writer/notebook/command.rs#L484-L499) before reducer construction. Its unit test covers filtering, document scope, bounds and raw-query visibility. The notebook stage, reservation and replay code is unchanged. Selected retrieval remains on its existing path.

The Writer subprocess uses a modeled provider and exercises the retained-Store condition after page-only deletion. It does not create or delete a physical tablet page.
