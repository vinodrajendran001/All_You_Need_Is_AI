---
type: source-summary
created: 2026-12-11
updated: 2026-12-11
source_id: src-2026-12-09-rene-corail-gh-secure
source_title: "Secure your repository in two minutes with gh secure"
source_author: "Xavier René-Corail"
source_url: "https://blog.github.com/security/secure-your-repository-in-two-minutes-gh-secure/"
tags:
  - source/summary
  - security
  - developer-tools
  - software-supply-chain
source_ids:
  - src-2026-12-09-rene-corail-gh-secure
status: active
---

# Xavier René-Corail - Secure Your Repository with gh secure

## Summary

Xavier René-Corail introduces **`gh secure`**, "a free GitHub CLI extension from the GitHub Security
Lab" that "checks what’s enabled and helps you configure what’s missing" on a repository. Given
administrator access to a public repository, it configures five settings in one pass: branch
protection, private vulnerability reporting, secret scanning with push protection, Dependabot alerts
and security updates, and code scanning with CodeQL. The post walks through each setting, citing a real incident for four of them. It is a [[GitHub]] product announcement about GitHub's own
features. It does not mention AI or agents, and it reports no adoption or effectiveness data.

## Key claims

### What the tool does and does not do

- Install with `gh extension install GitHubSecurityLab/gh-secure`, then run `gh secure --yes`.
- "`gh secure` does not change your source code, only the repository settings." Dependabot, secret
  scanning and code scanning notify about issues "but will not change your code without your
  approval".
- `--dry-run` previews every change without applying it.
- If the repository already has active rulesets, it "warns you before enabling legacy branch
  protection" and "asks rather than quietly stack rules you didn't want".
- It covers "most of the same ground" as GitHub's earlier "6 security settings every GitHub maintainer
  should enable this week" list. It does not add a `SECURITY.md` file, which that list includes. The
  post calls the tool "a starting point, not a full security program".

### Five settings, four incidents

| Setting | What it does | Incident cited |
| --- | --- | --- |
| Branch protection | Requires a reviewed pull request before a change lands | 2021: a backdoor pushed into PHP's source under the commit message `[skip-ci] Fix typo`, reverted before release but after reaching the development branch |
| Private vulnerability reporting | A confidential reporting channel with structured fields for details, proof of concept and impact | None; framed as preventing zero-day leaks via public issues |
| Secret scanning and push protection | Blocks pushes containing supported secret types; also scans history | Uber's 2014 breach, via an access key an engineer had posted publicly on GitHub |
| Dependabot | Alerts on known vulnerable dependencies; security updates can open a fix pull request | Equifax: a fix for the Apache Struts vulnerability "was available months before the attack" |
| Code scanning with CodeQL | Flags query-recognizable bug classes in the project and in pull requests | Meshery SQL injection found by GitHub Security Lab; advisory sent February 12, 2024, patched February 18, CVE-2024-35181 and CVE-2024-35182 |

Two operational notes. A leaked credential must be revoked or rotated: "deleting it from the latest
commit isn’t enough". Dependabot fixes still need maintainers to "review, test, merge, and actually
deploy" them. Code scanning also covers unsafe GitHub Actions workflow patterns, "which matters because
workflows are code with credentials attached", and its findings "don't block merges unless you
configure that separately". Secret scanning, code scanning and Dependabot "are free for public
repositories".

## Why it matters

*Vault reading:* the post is about human maintainers, but each of the five settings is a deterministic
control at the repository boundary, and it does not care whether a person or an agent made the push.
That fits the principle on [[Agent Security and Governance]] that enforcement belongs in layers the
actor cannot edit. A push-protection block or a required review applies to a coding agent with
repository credentials the same way it applies to a contributor. The Cloudflare argument in
[[Cloudflare - Open-Sourcing the New Security-Audit Skill]], that agent-written code quietly breaks old
assumptions, is the kind of risk these baseline settings partly catch. For the [[GitHub]] entity page
it is a security-tooling counterpart to the vault's cost and porting material.

## Tensions / open questions

- **Alerts, not gates.** Dependabot and code scanning notify rather than block, and code-scanning
  findings block merges only if configured. A repository with all five on can still merge a flagged
  change.
- **Public repositories only.** The tool targets public repositories. The post says private
  repositories "aren’t a safe place to store credentials either" but does not say whether the tool
  helps there.
- **Incidents are illustrative.** The post does not show that any of the four incidents would have been
  prevented by the tool as configured.
- **No agent-specific controls.** Nothing addresses agent identities, scoped tokens for bots, or
  required human review of agent-authored pull requests.

## Affected pages

- [[GitHub]]
- [[Agent Security and Governance]]

## Raw capture

- [[knowledge-base/raw/sources/Secure your repository in two minutes with gh secure]]

## Citations

- Canonical URL: <https://blog.github.com/security/secure-your-repository-in-two-minutes-gh-secure/>
- By Xavier René-Corail on the GitHub blog, published December 9, 2026; captured December 10, 2026. The
  captured link carried a `utm_source` tracking parameter, removed here.
- Incident references are the post's own (php.watch, an FTC press release, a GitHub Security Lab
  advisory); the Equifax claim has no link in the capture.

## Related pages

- [[GitHub]]
- [[Agent Security and Governance]]
- [[AI Code Review]]
- [[Cloudflare - Open-Sourcing the New Security-Audit Skill]]
- [[AI-Native Software Development Lifecycle]]
