# One caller, two check sets

Both caller repositories use the same 12-line file at `.github/workflows/pilot.yml`. The pilot targets only `pilot-router-base`. The central router declares three reusable workflow paths explicitly. The policy selects jobs by the full caller repository name. A new kind of check takes one new workflow and a corresponding job and policy change centrally.

## What runs

| Caller | Required Build | Compatibility | Format |
| --- | --- | --- | --- |
| PTR-78 | Compile and test a synthetic C program | Intentionally fail a v1 vs v2 probe | Off |
| WorldOfPens | Compile and test the same program | Off | Check a JSON fixture |

Off jobs may appear as skipped. Compatibility is a real failure and can turn the overall workflow red. Only the Build context should be required. No `continue-on-error`, bypass actor, inherited secret, or caller checkout is needed.

## Live pull request evidence

Both public PRs used caller blob `61dca7f806193771b3df83f6487458e3b2cb98e6` and [router revision 6f39fe4](https://github.com/Achrobat/Test-Repo-4-Public/tree/6f39fe4faf08d77e726d027c8b579982bb240a04) for their final runs. Compare [PTR-78's caller](https://github.com/Achrobat/PTR-78/blob/cd7c8a67cfdb448514e45d9d5c3004f8b03b018b/.github/workflows/pilot.yml) and [WorldOfPens' caller](https://github.com/Achrobat/WorldOfPens/blob/3e4167500cc4185f9d75911b20502d0896870f0a/.github/workflows/pilot.yml).

| Pull request and test | Plan | Build | Other jobs | GitHub mergeStateStatus |
| --- | --- | --- | --- | --- |
| [PTR-78 #11](https://github.com/Achrobat/PTR-78/pull/11) • [missing route](https://github.com/Achrobat/PTR-78/actions/runs/50881979107) | Failed | Failed closed | Both skipped | BLOCKED |
| PTR-78 • [bad expected value](https://github.com/Achrobat/PTR-78/actions/runs/50882198343) | Passed | Failed, expected 41 and built 42 | Both skipped | BLOCKED |
| PTR-78 • [final run](https://github.com/Achrobat/PTR-78/actions/runs/50882475752) | Passed | Passed | Compatibility failed, Format skipped | UNSTABLE, merge button enabled |
| [WorldOfPens #13](https://github.com/Achrobat/WorldOfPens/pull/13) • [final run](https://github.com/Achrobat/WorldOfPens/actions/runs/50882485566) | Passed | Passed | Format passed, Compatibility skipped | CLEAN |

PTR-78 began with [no entry](https://github.com/Achrobat/Test-Repo-4-Public/blob/ea22aa5d380f2f862deb2ff244ca963f1b276124/routes.json). Its [second policy](https://github.com/Achrobat/Test-Repo-4-Public/blob/e8040ff813cdbe3ef2c324bb6817b06159adc8d7/routes.json) selected Build alone. The [final policy](https://github.com/Achrobat/Test-Repo-4-Public/blob/6f39fe4faf08d77e726d027c8b579982bb240a04/routes.json) corrected the expected answer and opted into Compatibility. Empty commits triggered new PR events without changing the child workflow. [WorldOfPens also passed before the policy changes](https://github.com/Achrobat/WorldOfPens/actions/runs/50881994644).

## What GitHub enforced

The [PTR-78 rule](https://github.com/Achrobat/PTR-78/rules/30151935) and [WorldOfPens rule](https://github.com/Achrobat/WorldOfPens/rules/30151938) apply only to `refs/heads/pilot-router-base`. Both are active, require an up-to-date branch, have empty bypass lists and select only `CI / build / Build` from GitHub Actions (app 15368). GitHub's GraphQL `isRequired` returned true for this check alone. The first failed run was inspected after the rule was installed. The second failed run and both final runs executed under the rules.

| Exact check-run context | PR merge box label |
| --- | --- |
| `CI / Plan` | `Pilot / CI / Plan (pull_request)` |
| `CI / build / Build` | `Pilot / CI / build / Build (pull_request)` |
| `CI / compatibility / Compatibility` | `Pilot / CI / compatibility / Compatibility (pull_request)` |
| `CI / format / Format` | `Pilot / CI / format / Format (pull_request)` |

Disabled calls produced the shorter skipped contexts `CI / format` and `CI / compatibility`. The PTR-78 merge box marked Build **Required**, showed Compatibility failing, and offered the enabled **Merge pull request** button with no override. The viewer was an administrator subject to the rule. No second account, actual merge, or queue run was tested. `mergeable` alone was also true during blocked cases, so use the required flags, `mergeStateStatus` and merge box together.

The isolated branches have independent histories. No existing default branch changed. Separate existing `pull_request_target` automation reported startup failures outside the pilot's PR check rollup. It was left untouched. The synthetic alias in the policy supports a separate routing-only fixture. A digest can be guessed and provides no access control.

## Trust and failure handling

The router checks `job.workflow_repository` and `job.workflow_sha`, then reads `routes.json` over HTTPS from the exact resolved central commit. The nested local workflow paths resolve with the router. The selector is GitHub's `github.repository`, matched directly or by its digest. The caller and all pilot workflows use `permissions: {}`.

The router rejects an unknown repository, incomplete or extra fields, invalid types, disabled Build, or invalid fixture. The Build call uses `always()` and requires both a successful plan and an affirmative build output. The missing entry produced a failed required check. An unavailable workflow that produces no matching check should leave the rule waiting.

## Deployment considerations

Protect the shared release ref and review caller-workflow edits. The branch follows future central changes automatically. Use a staged release ref for a small group before rolling changes out broadly. Pinning a caller to a SHA would require caller edits for upgrades. A required check name tied to GitHub Actions alone does not authenticate the specific workflow file. Keep required names stable and unique, and protect caller changes separately. Recheck branch requirements before renaming jobs. Supply only the permissions real build jobs need. Avoid running untrusted pull request content with privileged credentials.

The `merge_group` trigger is configured for the pilot base. Testing a queue requires a separate queue-enabled environment. Do not infer queue behavior or an actual merge from PR check results.
