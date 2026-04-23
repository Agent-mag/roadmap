<div align="center">

<img src="https://raw.githubusercontent.com/Agent-mag/.github/main/profile/agentmag-readme-banner.png" alt="Agent Mag" width="540" />

<br /><br />

# Roadmap & Proposals

**Public roadmap, feature proposals, and RFCs for Agent Mag.**

This is where you shape what gets built next.

[![Website](https://img.shields.io/badge/theagentmag.com-000?style=for-the-badge&logo=google-chrome&logoColor=white)](https://theagentmag.com)
[![License: MIT](https://img.shields.io/badge/License-MIT-000?style=for-the-badge)](LICENSE)

</div>

---

## How This Works

Agent Mag's platform ([theagentmag.com](https://theagentmag.com)) is proprietary. But what we **build** is shaped by the community. This repo is the public interface for that.

### Separation of Concerns

| Where | What |
|-------|------|
| **This repo** | Feature proposals, RFCs, roadmap, public discussion |
| [**Agent-mag/skills**](https://github.com/Agent-mag/skills) | Submit agent skill configs via PR |
| [**Agent-mag/tools**](https://github.com/Agent-mag/tools) | Submit open-source agent tools via PR |
| [**theagentmag.com/community**](https://theagentmag.com/community) | Real-time community chat and discussion |

---

## Propose a Feature

Want something built — a new tool, platform feature, integration, or improvement?

### 1. Check existing proposals

Browse [open proposals](https://github.com/Agent-mag/roadmap/issues?q=is%3Aissue+is%3Aopen+label%3Aproposal) to see if someone already suggested it. Upvote with 👍 if they did.

### 2. Open a proposal issue

Use the **Feature Proposal** template. Tell us:
- **What** you want built
- **Why** it matters — what problem does it solve?
- **Who** benefits — who's the target user?

### 3. Discussion

The community and maintainers discuss feasibility, scope, and priority.

### 4. Decision

We label proposals as:

| Label | Meaning |
|-------|---------|
| `approved` | We're going to build this |
| `community-build` | Open for community to build — we'll integrate it |
| `needs-rfc` | Needs a detailed proposal before we commit |
| `wontfix` | Not aligned with our direction — with explanation |

### 5. Build

Two paths depending on the outcome:

- **Standalone tool or skill** → contributor builds it in [Agent-mag/skills](https://github.com/Agent-mag/skills) or [Agent-mag/tools](https://github.com/Agent-mag/tools), submits via PR
- **Platform integration needed** → contributor builds the public-facing piece, Agent Mag team handles the private platform wiring

**Nobody ever needs access to the private codebase.**

---

## Submit an RFC

For larger features that need design discussion before building, create a proposal document:

1. Fork this repo
2. Create `proposals/YYYY-MM-title.md` using the [RFC template](proposals/TEMPLATE.md)
3. Open a PR — discussion happens in the PR comments
4. Once consensus is reached, we merge the RFC and create tracked issues

---

## Current Roadmap

We maintain our public roadmap using GitHub Projects. View the board:

**[View Roadmap →](https://github.com/orgs/Agent-mag/projects)**

### Priority Areas

| Area | Status | Description |
|------|--------|-------------|
| **Skills Registry** | ✅ Live | Open registry with `npx agentmag add` |
| **Tools Directory** | ✅ Live | 136+ free tools, searchable |
| **Agent Testing Tools** | 🟡 Building | Evaluation harnesses, replay testing |
| **Prompt Engineering Tools** | 🟡 Building | Linters, version control |
| **MCP Servers** | 📋 Planned | Model Context Protocol integrations |
| **Observability Tools** | 📋 Planned | Trace viewers, cost tracking |

---

## Guidelines

- **Be specific.** "Make the tools page better" isn't actionable. "Add filtering by language on /tools" is.
- **One proposal, one issue.** Don't bundle unrelated ideas.
- **Search first.** Duplicate proposals slow everyone down.
- **Be constructive.** Critique ideas, not people.

---

## License

MIT — see [LICENSE](LICENSE) for details.
