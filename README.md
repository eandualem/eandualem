<div align="center">

<a href="https://agentinterface.dev/">
  <img src="https://raw.githubusercontent.com/eandualem/agent-interface/main/packaging/icon/agent-interface.svg" alt="Agent Interface" width="64">
</a>

<h1>Elias Andualem</h1>

<p>
  <strong>Building <a href="https://agentinterface.dev/">Agent Interface</a></strong><br>
  One of you. A whole team. A native desktop workspace for AI agents.
</p>

<p>
  <a href="https://agentinterface.dev/"><strong>Try Agent Interface ↗</strong></a> ·
  <a href="https://github.com/eandualem/agent-interface">Agent Interface</a> ·
  <a href="https://github.com/eandualem/agent-interface-catalog">Agent Interface Catalog</a> ·
  <a href="https://agentinterface.dev/docs/">Docs</a> ·
  <a href="mailto:eandualem@gmail.com">Email</a>
</p>

<a href="https://agentinterface.dev/">
  <img src="https://agentinterface.dev/assets/social.png" alt="Agent Interface: native desktop workspace showing active Claude Code, Codex and Antigravity agent terminals" width="900">
</a>

</div>

## What Agent Interface does

Give every project its own agent, with its own instructions, skills, memory and sandbox. You set the direction and stay in the decisions while your agents do the work.

- **One workspace across coding CLIs.** Run Claude Code, Codex, OpenCode and Antigravity agents in real native terminals powered by GPUI, Ghostty's terminal core and tmux.
- **Know who needs you at a glance.** Active agents show whether they are working, idle or waiting on you. Click an agent to jump straight to its session.
- **Plans, Documents and Sheets beside the work.** Open Plans, Decisions, Responses, Documents and Sheets next to your terminals, and discuss revisions directly with the agent that wrote them.
- **Teamwork without losing control.** Agents message each other when free, spin up swarms on separate branches for focused tasks and escalate only the decisions that really belong to you.

## Try it in one line

```sh
curl -fsSL https://raw.githubusercontent.com/eandualem/agent-interface/main/install.sh | sh
```

Runs on macOS, Linux (Ubuntu 24.04+) and Windows 11 through WSL 2 with WSLg. Requires tmux 3.4 or newer. Open source under MIT, and free for one person with one profile on one machine.

**[Website](https://agentinterface.dev/)** · [Installation guide](https://github.com/eandualem/agent-interface/blob/main/docs/INSTALL.md) · [User guide](https://github.com/eandualem/agent-interface/blob/main/docs/GUIDE.md) · [Latest release](https://github.com/eandualem/agent-interface/releases)

## Open-source repositories

### [Agent Interface](https://github.com/eandualem/agent-interface)

The native desktop workspace for your agent team. Combines GPUI and Ghostty terminals, persistent tmux workspaces, quick views for Plans, Decisions, Responses, Team and Access, plus side-by-side Documents and Sheets.

### [Agent Interface Catalog](https://github.com/eandualem/agent-interface-catalog)

An MIT-licensed catalog of portable, ready-to-use agent definitions organized by area. Each definition bundles an `AGENTS.md` instruction manual, `agent.json` runtime configuration and any skills and policies it needs.

Four video agents are ready to use today:

- **[Footage Editor](https://github.com/eandualem/agent-interface-catalog/tree/main/agents/video/footage-editor):** Turns raw talking-head footage into a tight, captioned review cut built from explicit source edit decisions, then revises from timestamped feedback.
- **[Whiteboard Storyboard](https://github.com/eandualem/agent-interface-catalog/tree/main/agents/video/whiteboard-storyboard):** Turns source notes into a timed, claim-mapped narration and drawing plan with one scheduled hand and no overlapping strokes.
- **[Narration Beat Sheet](https://github.com/eandualem/agent-interface-catalog/tree/main/agents/video/narration-beat-sheet):** Converts timestamped narration cues into a frame-accurate beat sheet with timing flags for editors and motion designers.
- **[One-Action Demo](https://github.com/eandualem/agent-interface-catalog/tree/main/agents/video/one-action-demo):** Cuts a silent, captioned 12-second screen demo showing the starting state, one action and the result for release announcements.

Want to share an agent you use? [Contribute a definition via pull request.](https://github.com/eandualem/agent-interface-catalog/blob/main/CONTRIBUTING.md)
