# AGENTS.md

This repository is the GitHub profile of `PSanetra`. `README.md` summarizes historical open source contributions (PRs, issues, commits).

## Structure of README.md

1. Intro
2. 🌍 Open Source Contributions: highlights, collapsible "PRs by Projects" table, collapsible issues summary, collapsible full PR list
3. 🏢 Open Source by codecentric (collapsed): stats line, repository table, notable work
4. 🛠️ Own Projects (collapsed): stats line, project table
5. 📅 Timeline: PRs and issues per year

Keep contributions to `codecentric/*` and `PSanetra/*` separate from external projects.

## Gathering data

Use the `gh` CLI. Search API calls are rate limited, so pause between them.

```sh
gh api -X GET search/issues -f q="author:PSanetra type:pr" --paginate     # PRs (merged = pull_request.merged_at set)
gh api -X GET search/issues -f q="author:PSanetra type:issue" --paginate  # issues
gh api -X GET search/commits -f q="author:PSanetra -user:PSanetra" --paginate
gh api -X GET search/commits -f q="author:PSanetra org:codecentric" --paginate
gh api -X GET search/commits -f q="\"Philip Sanetra\" -author:PSanetra"  # co-authored / credited commits
```

- Commit search returns at most 1000 results and only covers default branches. Split queries if needed.
- Exclude copies and mirrors of upstream repositories, which show up a lot in commit search. Only count commits in canonical upstream repos.
- A PR shown as "closed" may still have landed as a co-authored commit (example: Keycloak `65bdf1a`). Check before treating it as rejected.
- Verify claims such as CVEs and features against primary sources (CVE records, commits) instead of issue titles.

## Content rules

- Refer to projects by their official names as found in their README titles, e.g. "Apache Avro" rather than `apache/avro`. The full PR list is the exception and keeps `owner/repo#number`.
- Name choices set by the owner: "OpenFeature Providers for .NET", "GraphQL .NET", "Terraform provider for Keycloak", "KubeOps (.NET Kubernetes Operator SDK)".
- Highlights list only substantial contributions. Typos, docs-only and other trivial PRs belong in the full list only.
- Don't show star counts.
- Include forks only if they add significant exclusive features of their own (e.g. kfee).
- Update the timeline and the full PR list together, and keep them consistent.

## Editing and committing

- Edit text with file edit tools, not `sed` or scripts.
- Use Conventional Commits, e.g. `docs: add kfee to own projects`.
- Never mention AI assistance in commits, and don't add `Co-Authored-By` trailers.
