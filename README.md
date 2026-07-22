# FrontierGTM Skills

Open, inspectable GTM workflows for AI, infrastructure, developer-tool, cloud, data, and technical B2B companies.

Each skill follows the [Agent Skills](https://agentskills.io) format and packages a focused workflow, evidence standards, operating boundaries, and a concrete executive deliverable. The collection works with Codex, Claude Code, Hermes Agent, Cursor, and other compatible agents. OpenAI plugin and Claude marketplace metadata are included for supported plugin surfaces.

## Skills

| Skill | Use it to | Deliverable |
| --- | --- | --- |
| `frontiergtm-strategy` | Make the governing choices for where to play, how to win, and what not to do | An evidence-grounded GTM strategy and 90-day decision agenda |
| `frontiergtm-scan` | Diagnose positioning, buyer clarity, differentiation, proof, and conversion | A scored GTM diagnosis and three ranked moves |
| `frontiergtm-signal` | Research recent market and competitor changes worth acting on | A source-backed executive signal brief |
| `frontiergtm-launch` | Pressure-test and plan a coordinated market launch | A launch verdict, thesis, claim stack, and 14-day plan |
| `frontiergtm-account-brief` | Prepare for a target account using public evidence and supplied context | A sales-ready account thesis and conversation plan |
| `frontiergtm-agent-blueprint` | Decide whether and how a recurring GTM job should become an agent | A build/no-build decision and governable system blueprint |

## Quick install

Install the collection with the universal Agent Skills installer:

```bash
npx skills add frontiergtm/frontiergtm-skills
```

The installer supports Codex, Claude Code, Cursor, and other compatible agents. Choose the user or project scope offered by your client.

## ChatGPT Work and Codex plugin

Add the public FrontierGTM marketplace:

```bash
codex plugin marketplace add frontiergtm/frontiergtm-skills
codex plugin add frontiergtm@frontiergtm
```

Alternatively, open `/plugins`, select the FrontierGTM marketplace, and install the FrontierGTM plugin there. Start a new task after installation. OpenAI plugins are available in ChatGPT Work mode and supported Codex surfaces, not standard Chat mode or mobile.

## Hermes Agent

```bash
hermes skills tap add frontiergtm/frontiergtm-skills
hermes skills search frontiergtm
hermes skills install frontiergtm/frontiergtm-skills/frontiergtm-scan
```

Replace `frontiergtm-scan` with any skill in the collection.

## Manual installation

Copy one or more folders under `skills/` into the skill directory used by your agent:

- Codex project: `.agents/skills/`
- Codex user: `~/.agents/skills/`
- Claude Code project: `.claude/skills/`
- Claude Code user: `~/.claude/skills/`

## Trust and privacy

- No bundled executable scripts
- No FrontierGTM account or API key required
- No telemetry or automatic data transmission to FrontierGTM
- No automatic external actions
- All instructions and references are readable before installation

The host agent uses only the files, context, tools, and permissions the user chooses to provide. Review third-party skills before enabling them, and keep a human approval step before consequential external actions.

## About FrontierGTM

[FrontierGTM](https://www.frontiergtm.ai) combines senior GTM consulting, public web agents, open skills, and custom agent systems for companies building AI and technical infrastructure.

The skills in this repository are released under the MIT License.
