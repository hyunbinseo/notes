---
name: dependabot-triage
description: Find and dismiss noisy (dev-only) Dependabot alerts across the user's GitHub account and chosen orgs.
disable-model-invocation: true
---

Never dismiss an alert before the user confirms.

## 1. Fetch

If a digest email is pasted, use Email. Otherwise, infer the mode from the request, or ask with AskUserQuestion if unclear:

- **Email**: alerts in the digest, matched by repo, package, and CVE/GHSA ID. Report ones no longer open.
- **Recent**: open alerts created in the last N days (default 7), all repos of the chosen owners.
- **All**: all open alerts, all repos of the chosen owners.

For Recent and All:

1. List orgs with `gh api user/orgs --paginate --jq '.[].login'`.
2. Unless the request names the owners, ask which to include: the user's account and each org. Use AskUserQuestion with `multiSelect`, or a labeled list in chat if there are more than 4.
3. List repos for each chosen owner with `gh repo list <owner> --limit 1000 --no-archived` (the default limit is 30).

Fetch alerts in parallel (at most 10 at a time), saving stdout and stderr to separate files per repo (on failure, stdout includes the error body, so don't parse it as alerts):

```shell
gh api "repos/<owner>/<repo>/dependabot/alerts?state=open&per_page=100" --paginate \
  --jq '.[] | {html_url, number, created_at, dependency, advisory: (.security_advisory | {ghsa_id, cve_id, classification, severity, summary})}'
```

On 403, read the error message. If rate limited, wait and retry. Otherwise, skip the repo: count it if it's archived or has alerts disabled; name it if unauthorized (don't run `gh auth refresh`). Report other errors.

## 2. Classify

Only alerts with `development` scope (`dependency.scope`) can be noise. Keep one open if any apply:

- The package is malware (`classification: malware`) or compromised, since it runs on dev machines and CI.
- CI runs the package on untrusted input (e.g. PR content).
- It affects what ships: bundlers include imported devDependencies, and a build tool's flaw can end up in its output (e.g. XSS in generated code). If unsure, check the advisory, `package.json`, and imports.

## 3. Confirm

List proposed dismissals grouped by advisory, highest severity first. If the reason differs by repo, put it on the alert's line.

```markdown
**<package>** (<severity>): <advisory summary>
Noise: lint only

- A1: [<owner>/<repo>#<number>](html_url)
- A2: [<owner>/<repo>#<number>](html_url)
```

Then list dev alerts kept open (with reasons), non-dev alert counts per repo, skipped repos, and errors.

End by asking to dismiss N alerts in the named repos as "tolerable risk".

## 4. Dismiss

Dismiss only the alerts the user confirmed, one at a time:

```shell
gh api -X PATCH "repos/<owner>/<repo>/dependabot/alerts/<n>" \
  -f state=dismissed -f dismissed_reason=tolerable_risk \
  -f dismissed_comment="Dev-only dependency; not shipped"
```

Report counts per repo and any errors. Ask before retrying a failure with different parameters.
