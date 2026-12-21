# One PR caller with path-specific checks

[WorldOfPens #13](https://github.com/Achrobat/WorldOfPens/pull/13) runs the image check. [PTR-78 #11](https://github.com/Achrobat/PTR-78/pull/11) skips it and shows a deliberately red advisory check. Leave both examples open.

The final runs resolved [the same shared revision](https://github.com/Achrobat/Test-Repo-4-Public/tree/48f49671b0558a2aaec55590afd6d2b6e0007601). The [PTR-78 caller](https://github.com/Achrobat/PTR-78/blob/119c838935977a7f165b424dd7c5a79703e34a6e/.github/workflows/pilot.yml) and [WorldOfPens caller](https://github.com/Achrobat/WorldOfPens/blob/c53fbf5b54292e4646b92c3bce2c95a9a202e880/.github/workflows/pilot.yml) share blob `a1ff0864e37bf9b40e133ad648c0c39860488ea5`. Each test branch proposes one caller update against its isolated base. Subsequent fixture commits leave that caller unchanged.

## What changed the result

| Test | Required build | Image route | Other checks | Merge state |
| --- | --- | --- | --- | --- |
| [WorldOfPens before PNG](https://github.com/Achrobat/WorldOfPens/actions/runs/50885513265) | Passed | Skipped | Format passed | CLEAN |
| [WorldOfPens after adding one PNG](https://github.com/Achrobat/WorldOfPens/actions/runs/50885757559) | Passed | Matched, dry run passed | Format passed | CLEAN |
| [PTR-78 negative control](https://github.com/Achrobat/PTR-78/actions/runs/50885510607) | Failed, expected 41 and built 42 | Skipped | Compatibility failed | BLOCKED |
| [PTR-78 restored](https://github.com/Achrobat/PTR-78/actions/runs/50885767676) | Passed | Skipped | Compatibility failed | UNSTABLE, merge enabled |

[The only child change between the two WorldOfPens runs](https://github.com/Achrobat/WorldOfPens/commit/c53fbf5b54292e4646b92c3bce2c95a9a202e880) was a 68-byte PNG. The central change corrected only PTR-78's expected answer. The planner evaluates the entire PR diff. A text-only follow-up commit in a PR that still includes a PNG will keep selecting the image job.

## Labels and required checks

GitHub adds the workflow name and event to the PR display. Select the middle column when configuring checks.

| PR merge box | Check-run context | Required |
| --- | --- | --- |
| `CI / PR / Plan (pull_request)` | `PR / Plan` | No |
| `CI / PR / build-and-test (pull_request)` | `PR / build-and-test` | Yes |
| `CI / PR / Compatibility (pull_request)` | `PR / Compatibility` | No |
| `CI / PR / Format (pull_request)` | `PR / Format` | No |
| `CI / PR / Optimize images (pull_request)` | `PR / Optimize images` | No, skipped |
| `CI / PR / Optimize images / Compress and make a PR if needed (pull_request)` | `PR / Optimize images / Compress and make a PR if needed` | No, matched |

The original build appeared as `Pilot / CI / build / Build (pull_request)`. The revised [Build and test router](.github/workflows/build-and-test.yml) runs build, Compatibility and Format directly. This removes a nested call and its name from each. The shared router still needs a calling job. GitHub displays its name along with the caller workflow and offers no prefix-hiding key in the [supported call syntax](https://docs.github.com/en/actions/reference/workflows-and-actions/reusing-workflow-configurations). Inlining the image job would remove its last level but also its independent reusable workflow. Moving jobs into every caller would defeat centralized distribution.

The [PTR-78 rule](https://github.com/Achrobat/PTR-78/rules/30151935) and [WorldOfPens rule](https://github.com/Achrobat/WorldOfPens/rules/30151938) are strict status checks scoped only to `refs/heads/pilot-router-base`. Each selects GitHub Actions app 15368 with zero bypass actors. The old context stayed required while the new runs started. Each rule then switched directly from `CI / build / Build` to the observed `PR / build-and-test`. GraphQL marked only that context required. No rule was disabled. Coordinate naming changes with the rule update because the old name will wait indefinitely on new runs. Update the target branch caller during a real rollout. These isolated base branches retain the prior caller, so new PRs based on them must include the revised caller too.

## Which changes qualify

The caller has no top-level path filter. Every relevant PR reaches the required build. Only Plan has `pull-requests: read`. It uses the GitHub token to paginate [the PR files API](https://docs.github.com/en/rest/pulls/pulls#list-pull-requests-files), checks base and head SHAs before and after, verifies a complete unique list and outputs only a count. It does not check out PR code or run filenames as shell input. Changed-file metadata comes from GitHub. Policy comes from [routes-v2.json](routes-v2.json) at the trusted router's resolved `job.workflow_sha`. The digest alias is a lookup convenience, not access control.

A lowercase `.png` suffix counts at the root or any depth for added, modified, copied or renamed destination files. Deletions and uppercase `.PNG` do not count. Seven local cases covered these choices, a page-two match, stale SHAs, duplicate names, incomplete data and the 3,000-file API cap. An API error, stale snapshot, count mismatch or over-limit PR fails Plan. Build always runs and requires a successful plan and an explicit build decision. This conservative choice blocks the public PR even when only path discovery failed. A production system handling very large PRs could use an immutable Git diff instead. The two API reads are a consistency check, not an atomic snapshot.

## How this maps to GTNH

- The [GT5 build caller](https://github.com/GTNewHorizons/GT5-Unofficial/blob/03028ff5f6f62bfc773e40c4c1e7a6c2e3e7a30e/.github/workflows/build-and-test.yml) and [shared build](https://github.com/GTNewHorizons/GTNH-Actions-Workflows/blob/472d881c9190d4357d81219b37328c8b7327274b/.github/workflows/build-and-test.yml) use **Build and test**. A sampled GT5 context was `build-and-test / build-and-test`. The pilot keeps the shared name and leaf `build-and-test`, compiling a synthetic C program. Compatibility and Format are separate synthetic probes.
- The [GT5 image caller](https://github.com/GTNewHorizons/GT5-Unofficial/blob/03028ff5f6f62bfc773e40c4c1e7a6c2e3e7a30e/.github/workflows/optimize-images.yml) uses **Optimize images** with `**/*.png` on PRs and pushes targeting `master`, `main` or `release/**`. Its [shared workflow](https://github.com/GTNewHorizons/GTNH-Actions-Workflows/blob/472d881c9190d4357d81219b37328c8b7327274b/.github/workflows/optimize-images.yml) is **Check for image compression**, with leaf **Compress and make a PR if needed**. The real job inspects added and modified paths on non-draft PRs and can scan the tree for drafts or pushes. It runs optipng and may push changes and create a PR for a non-draft PR.
- The pilot uses those labels on a [read-only dry run](.github/workflows/optimize-images.yml). The job validates a positive count. It never reads image bytes, inherits secrets, compresses, pushes or creates a PR. The pilot uses the PR diff even on drafts, omits push handling and skips image selection on `merge_group`. Write-back needs a separate trust and permission review, especially for forks.

Both public merge boxes showed the required badge and an enabled ordinary merge button. The viewer was an admin with no bypass in either pilot rule. No second account, merge, queue or fork was exercised. Protect caller edits and central release branches before rollout. Pinning the caller to a commit trades automatic updates for explicit upgrades. [Earlier evidence](https://github.com/Achrobat/Test-Repo-4-Public/blob/a787ca5/README.md) covers the original router, missing-route failure and opt-in tests. That version remains for the isolated base callers.
