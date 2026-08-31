## ReviewGate

AI code review that enforces **your team's standards** — the rules from your own repository,
not "best practices" in general.

One engine in four places: inside your coding agent (MCP), at `pre-commit`, at `pre-push`, and
on the merge or pull request. It talks to your pipeline in exit codes, it is allowed to stay
silent, and it does not block by default.

Free · self-hosted · your own model key · no account, no sign-up · the code never leaves your
infrastructure.

- **Product and documentation** — https://reviewgate.dev
- **Releases** — [reviewgate](https://github.com/ReviewGate/reviewgate) (binaries for six platforms)
- **Sandbox from the write-up** — [service-desk](https://github.com/ReviewGate/service-desk):
  its git history is the scenario, every run is reproducible
- **Demo gallery** — 13 repositories below, each with a pull request carrying a full review
  cycle: findings → fixes → incremental re-review → discussion in threads

The source is not published. What you can check instead: the review policy is YAML in your own
repository, the output is `--json` plus exit codes, and `SHA256SUMS` sit next to the binaries.
