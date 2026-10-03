# Model trials

What each reviewer and implementer model actually caught, missed or failed on, in this build. The review tiers in [build-process.md §3.4](https://github.com/diegoami/imperial_conquest_2/blob/main/docs/build-process.md#34-why-the-reviewers-model-differs-from-the-implementers) cite this page when they substitute a model. It records the substitution's cause, the probes, the substitute, and what it caught or missed against the reviews before it. **This page is append-only**: a later entry corrects an earlier one, and nothing is rewritten.

## 1. Luna's terse approval of a six-task plan, and Sol's seven findings (2026-10-03)

Plan PR [#632](https://github.com/diegoami/imperial_conquest_2/pull/632) (T114–T119) was reviewed by GPT-6 Luna (`openai/gpt-6-luna`, high). It approved with a two-line comment that named no findings. Its transcript showed 27 tool calls over the entries, reports and code symbols, so it had read them. The PR merged as 723fb9b. At the user's request, a post-merge review by GPT-6 Sol (`openai/gpt-6-sol`) [found seven blocking defects](https://github.com/diegoami/imperial_conquest_2/pull/632#issuecomment-5973228759), every one real:
- an assertion that a session's active seat is the shuffled first nation (false whenever that nation is an AI);
- an impossible Fisher–Yates count;
- a seed-pinned test missing from Owns;
- a two-command dialog that could commit half a transfer;
- a headless check whose turn order T119 would change;
- an untested port gate;
- two Done-when lines that were not runnable.

These were fixed in [#641](https://github.com/diegoami/imperial_conquest_2/pull/641). On #641, Sol also rejected the main session's first arithmetic for R8, correctly. **Outcome:** the user's review-tier rule of 2026-10-03 (Sol for complex reviews, plan PRs with contracts included).

## 2. Sol on its first code review (fix 594, 2026-10-03)

On [PR #640](https://github.com/diegoami/imperial_conquest_2/pull/640), Sol (at high, before the user's effort rule) found and **ran** an overflow: `disembark-army <army> -2147483648 3` threw `OverflowException` from `LandingTile.ChebyshevDistance`. The rework round fixed it, and Sol approved the re-review.

## 3. The OpenAI account out of quota; GLM-5.3 substitutes (2026-10-03)

- **Error:** Sol's review of T27 ([#643](https://github.com/diegoami/imperial_conquest_2/pull/643)) failed at once: `Error: The usage limit has been reached`.
- **Probes** (one-prompt `opencode run`, stdin closed):
  - `openai/gpt-6-luna` failed with the same error, so the whole OpenAI account was out;
  - `opencode-go/glm-5.3` answered OK;
  - `opencode-go/deepseek-v4-pro` answered OK.
- **Substitutes:**
  - T27 had a DeepSeek implementer, so its review went to GLM-5.3 ([review](https://github.com/diegoami/imperial_conquest_2/pull/643#issuecomment-5973818930)). GLM reproduced the whole DoD itself, including the scrubbed, copied-away launch and a sidecar mutation, and named three real non-blocking points: the `.cs.uid` litter, the `DOTNET_ROOT` spellings, and the shipped `.pdb` files. Sol had not reviewed T27, so there was nothing to compare.
  - GLM-5.3 also reviewed plan PR [#644](https://github.com/diegoami/imperial_conquest_2/pull/644). It caught a provenance error the main session had introduced: a global rename turned "renamed from `post-v0.4.0`" into "renamed from `post-v1.0.0`". It also confirmed #641's R8.
- **Side incident:** GitHub returned 503s during the same hour. The review script's `gh pr comment` for #644 failed (`unexpected EOF`), yet the script printed `posted:` and exited 0. The main session recovered the review from the run's transcript export. Filed as bug [#645](https://github.com/diegoami/imperial_conquest_2/issues/645), and fixed in the review-tiers PR: a failed post now exits 5 and saves the review.
- **Outcome:** the user's substitute policy (GLM-5.3, then DeepSeek V4 Pro, then Luna; the family rule; Opus last unless Claude implemented), and Sol limited to `low` effort (`medium` at most, never `high`) once the credit returned.
