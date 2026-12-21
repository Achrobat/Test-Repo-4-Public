# Test-Repo-4-Public

## Shared CI

Each caller invokes [Router](.github/workflows/router.yml) on `main`. Change `routes.toml` to select checks. Add new jobs in the router. Both changes stay in this repository.

1. Add a repository to [routes.toml](routes.toml). Omitted flags inherit the defaults.
2. Copy [the caller](ci.yml.example) to `.github/workflows/ci.yml` in that repository.
3. Open a PR. If you want a merge gate, require `PR / build-and-test / Validate caller` only after verifying it on all active PRs.

```toml
[repositories.MyMod]
format = true
compatibility = true
```

[Build and test](.github/workflows/build-and-test.yml) validates the routing decision and caller YAML on PRs and merge groups. Add project-specific compilation separately. Compatibility flags Windows-incompatible paths. Format checks trailing whitespace in added lines available in GitHub's PR patches. Optimize images is a read-only dry run for lowercase `.png` paths. Disabled jobs appear as skipped.

The router reads its own revision of the config. Unknown callers, invalid flags, stale or incomplete file lists and PRs over 3,000 files fail the plan and build. Keep the hub and caller workflows under review. No secrets or write permissions are needed.
