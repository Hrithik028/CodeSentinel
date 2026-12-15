# Marketplace listing (CS-8)

Paste these into **developer.atlassian.com → Console → CodeSentinel Marketplace → Distribution → List on Marketplace**.

Submit from the **CodeSentinel Marketplace** app (`ari:cloud:ecosystem::app/ced0fd83-cabe-48c7-adcd-ca4440fa7b05`, same code, production deployed), not from the judge app `CodeSentinel`. Atlassian disables install-link sharing for an app once it is submitted to Marketplace, so the judge app must stay unsubmitted. To redeploy the Marketplace app, copy `forge/`, set `app.id` in `manifest.yml` to the ID above and run `forge deploy -e production`. The listing only needs to be *submitted* for the Codegeist Marketplace bonus; record the review ticket link in `docs/submission-checklist.md`.

## Basics

| Field | Value |
| --- | --- |
| App name | CodeSentinel |
| Tagline (≤ 80 chars) | Turn security findings into tracked, de-duplicated Jira work |
| Category | Code quality / Security (Software Development) |
| Hosting | Cloud, Forge (Runs on Atlassian is not claimed: egress to `api.github.com`, optional LLM host) |
| Pricing | Free |
| Product | Jira Cloud |
| Source | https://github.com/Hrithik028/CodeSentinel |
| Support | GitHub issues on the source repo |

## Summary (≤ 250 chars)

CodeSentinel scans your GitHub repository for hard-coded secrets, injection risks and unsafe patterns, then turns every critical and high finding into exactly one Jira issue, and closes it when the fix lands.

## Highlights

1. **Findings become Jira work, once.** Fingerprinted findings create one issue each; rescans never duplicate, fixes auto-resolve with a comment.
2. **CI or no CI.** Push a JSON report from GitHub Actions to a token-protected web trigger, or let the app scan the repo itself with a read-only PAT, hourly.
3. **Posture where teams look.** A dashboard gadget shows score, grade, severity counts, every open finding and the score trend across scans.
4. **Ask Rovo, or any AI client.** The CodeSentinel Security Analyst agent explains a finding and how to fix it, and starts a scan after you confirm. Three read-only MCP tools give other AI clients the same posture and findings, with secrets masked, filtered to projects the user can browse.

## Description

Security scanners find problems; teams fix tickets. CodeSentinel closes that gap inside Jira.

- Link a GitHub repository to a Jira project on the CodeSentinel project page.
- Findings at `critical` or `high` severity become issues labelled `codesentinel`, `sec-<rule>` and `sev-<severity>`, with location, a redacted excerpt and remediation guidance.
- Each issue carries a fingerprint. Rescans skip known findings, and findings that disappear are commented and transitioned to Done. If a revert brings the bug back, a new issue is opened.
- **Suggest fix** (opt-in per project) adds an advisory comment generated from the rule metadata and the redacted one-line excerpt only.
- Rovo: agent `CodeSentinel Security Analyst`, actions `get-security-posture`, `list-open-findings`, `explain-finding` and `start-security-scan`; the three read-only ones are exposed to Rovo Studio and MCP clients through the `rovo:mcp` module.

Privacy and security: GitHub PATs and scan tokens are stored only as encrypted secrets or hashes, never logged or shown again; file contents are never stored or logged; LLM use is off by default.

## Logo and video

- Logo (144×144): [`docs/assets/codesentinel-logo-144.png`](../assets/codesentinel-logo-144.png), from the 1024×1024 [`codesentinel-logo.png`](../assets/codesentinel-logo.png). Same shield, code bracket and tick as the demo video and Devpost thumbnail.
- YouTube video: https://youtu.be/GcHvpf0Njlo (2:59: one-minute 3D overview, then the live demo).

## Screenshots (1840×900 recommended)

1. `docs/screenshots/gadget-live.png` — dashboard gadget with score trend
2. `docs/screenshots/jira-issue-live.png` — generated issue
3. `docs/screenshots/suggest-fix-live.png` — advisory fix comment
4. `docs/screenshots/rovo-posture-demo-site.png` — Rovo chat answering "What is the security posture of SEC?"
5. `docs/screenshots/rovo-mcp-studio-tools.png` — the three MCP tools in Rovo Studio
6. `docs/screenshots/e2e-config-qa.png` — config page with linked repo

## Required links you provide

- Privacy policy: `https://github.com/Hrithik028/CodeSentinel/blob/main/docs/release/privacy.md`
- Partner profile: create one in the Marketplace partner console if you don't have one.
