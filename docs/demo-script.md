# Demo script

## Submitted video (2:59): 3D overview + live demo

[CodeSentinel: Security Findings That Close Themselves in Jira | Codegeist 2026 (Teaser + Live Demo)](https://youtu.be/GcHvpf0Njlo), 1080p at 60 fps. This is the video on the Devpost entry. Captions: [`video/codesentinel-teaser-and-demo.en.srt`](video/codesentinel-teaser-and-demo.en.srt).

- **0:00–0:59, 3D overview** (rendered in Blender, original music, no voice): code with floating warning, error and padlock objects → finding cards → GitHub Actions report → Jira issue cards → Suggest fix turns the SQL injection into a parameterized query → posture dashboard → Rovo explains SEC-6 and confirms a scan → MCP `tools/list` and `explain_finding` with `[REDACTED]` → "Found. Filed. Fixed." → logo.
- **0:59–2:59, live demo**: the 2:00 cut below, unchanged, after a 0.8 s crossfade. Add 0:59 to its timestamps.

Chapters: 0:00 Cinematic overview · 0:59 Intro: the vulnerable code · 1:13 Link a repository and scan from Jira · 1:24 One Jira issue per finding, no duplicates · 1:44 The fix closes the issue on its own · 2:11 Security posture dashboard · 2:21 Rovo agent explains and scans · 2:37 MCP tools for any AI client · 2:49 Wrap-up.

## Live demo (2:00)

[CodeSentinel: Security Findings That Close Themselves in Jira | Codegeist 2026 Demo](https://youtu.be/j9gppublO8E), 1080p at 60 fps. Every scene is a live screen recording on the demo site `one-atlas-cieg.atlassian.net` (Jira project `SEC`) and the [`codesentinel-demo`](https://github.com/Hrithik028/codesentinel-demo) repo. Captions: [`video/codesentinel-demo.en.srt`](video/codesentinel-demo.en.srt).

The story follows one SQL injection: `server.js` line 9, fixed in commit `6a496a9` (SEC-3 closed, score 25 → 35), then brought back by the revert `b1f8137` (SEC-6 opened, score 35 → 25).

| Time | Screen | Narration |
| --- | --- | --- |
| 0:00 | Title card | "Finding a vulnerability is rarely the problem. Getting it fixed is." |
| 0:06 | GitHub: `server.js` in `codesentinel-demo`, line 9 | "Line 9 of server.js builds a SQL query from whatever the user types." |
| 0:14 | Jira: CodeSentinel project page, **Scan now** | "CodeSentinel links the repository to a Jira project. One click scans it. Or every push to main does, through GitHub Actions." |
| 0:25 | Jira: SEC issue list | "Every serious finding becomes exactly one Jira issue. Scan again, and nothing is duplicated." |
| 0:35 | Jira: SEC-6 | "SEC-6 is that SQL injection: the file, the line, the code with secrets masked, and how to fix it." |
| 0:45 | GitHub: fix commit `6a496a9` | "It's open because of a revert. Earlier this week, one commit fixed the bug with a parameterized query." |
| 0:55 | Jira: SEC-3 in Done, with the CodeSentinel comment | "Nobody touched the ticket. The next scan no longer found the bug, so CodeSentinel closed SEC-3 on its own, and said why. When the revert brought the bug back, it opened SEC-6. Nothing slips through quietly." |
| 1:12 | Jira dashboard: CodeSentinel gadget with score trend | "The dashboard gadget shows the grade, every open finding, and the score trend." |
| 1:20 | Rovo chat: CodeSentinel Security Analyst explains SEC-3 | "Ask the Rovo agent about a finding. It answers from the live scan data: what the bug is, why it matters, and how to fix it." |
| 1:31 | Rovo chat: "Start a security scan of SEC", confirm | "And it can act. It checks with you first, then queues the scan." |
| 1:38 | Terminal: MCP `tools/list` and `tools/call` against the MCP web trigger | "Any other AI tool gets the same data through MCP. Three read-only tools, with secrets masked before anything leaves." |
| 1:50 | Closing card | "CodeSentinel. Security findings become Jira work. Fixed work closes itself." |

The MCP terminal shows only the environment variable names for the endpoint and token, never their values.

### YouTube title and description

Title: **CodeSentinel: Security Findings That Close Themselves in Jira | Codegeist 2026 Demo**

```text
CodeSentinel is an Atlassian Forge app that turns security scanner findings into tracked Jira work. It scans GitHub repositories for secrets and unsafe code, creates exactly one Jira issue per critical or high finding, and closes the issue on its own when the fix ships.

This demo follows one SQL injection end to end: found in the code, filed in Jira, fixed in a commit, closed automatically, then reintroduced by a revert and reopened. It also shows the dashboard gadget, the Rovo agent explaining a finding and starting a scan, and the read-only MCP tools.

Chapters
0:00 Intro: the vulnerable code
0:14 Link a repository and scan from Jira
0:25 One Jira issue per finding, no duplicates
0:45 The fix closes the issue on its own
1:12 Security posture dashboard
1:22 Rovo agent explains and scans
1:38 MCP tools for any AI client
1:50 Wrap-up

Source: https://github.com/Hrithik028/CodeSentinel
Demo repository: https://github.com/Hrithik028/codesentinel-demo
Marketplace: https://marketplace.atlassian.com/apps/603123223
Devpost: https://devpost.com/software/codesentinel-security-findings-as-tracked-jira-work

Built on Atlassian Forge with Rovo and MCP for Codegeist 2026.
```

## Live walkthrough (< 5 minutes)

A longer script for presenting the app live, including setup steps the video skips.

Target length: 4:30. Record at 1080p, with Jira in a clean browser profile. Have three tabs open: Jira dashboard, GitHub `codesentinel-demo`, and Rovo chat. Record on the Forge demo site (`forge site provision`), which includes Rovo.

| Time | Screen | Narration / action |
| --- | --- | --- |
| 0:00–0:20 | Title card, then the GitHub `codesentinel-demo` repo | "Security scanners find problems. Teams fix *tickets*. CodeSentinel turns findings into tracked Jira work, automatically and idempotently." |
| 0:20–0:50 | Jira → Project settings → **CodeSentinel** page | Link `https://github.com/Hrithik028/codesentinel-demo` to project `SEC`. Paste a read-only PAT (the field is write-only). The scan token appears once; copy it. Leave **LLM suggestions** opted in. |
| 0:50–1:20 | GitHub → Settings → Secrets | Add `SCAN_ENDPOINT` and `SCAN_TOKEN`. Show `.github/workflows/codesentinel.yml`: CLI `--json`, then `curl` to the web trigger. |
| 1:20–1:50 | GitHub Actions run → Jira issue list | Push a commit. The job turns green and the response shows `{"created":5,...}`. Jira gets five issues labelled `codesentinel`, `sec-SEC001`, `sev-critical`, and so on. Open SEC001: location, redacted excerpt, remediation, and the fingerprint footer. |
| 1:50–2:10 | Re-run the workflow | Point out idempotency: the response shows `{"created":0,"unchanged":5}`, with no duplicates. |
| 2:10–2:45 | Edit `server.js`: replace the key with `process.env.API_KEY`, then push | The SEC001 issue gets a "No longer detected" comment and moves to **Done**. Mention the line-shift caveat in one sentence (ADR 0002). |
| 2:45–3:15 | Jira dashboard gadget | Score/grade badge (F → better), severity counts, findings table with issue links, delta vs. the previous scan, and the `CI` source badge. Click **Scan now** on the config page; the badge switches to `App` (app-side GitHub scan, no CI needed). |
| 3:15–3:45 | Open a high issue → **Suggest fix** | An LLM comment appears: "AI-generated suggestion (advisory only) …". Note that it is opt-in and sends only the rule and the redacted excerpt. |
| 3:45–4:10 | Rovo chat | "What's the security posture of SEC?" then "List open critical findings". The **CodeSentinel Security Analyst** agent answers using the `getSecurityPosture` and `listOpenFindings` actions. |
| 4:10–4:30 | Rovo Studio, then MCP Inspector | Create an agent and add the **CodeSentinel MCP** tools (`rovo:mcp`). Then MCP Inspector: `tools/list` shows `get_security_posture`, `list_open_findings` and `explain_finding`; run one. Close: "Runs on Forge, listed on Marketplace, works from CI or without it." |

Backup plan: if a live step fails, cut to the pre-recorded clip of the same step from the rehearsal (keep one take of each step in `recordings/`, not committed).
