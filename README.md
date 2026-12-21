<h1><picture><source media="(prefers-color-scheme: dark)" srcset="docs/brand/my-agentic-fleet-mark-moving-on-dark.svg"><img align="right" height="84" src="docs/brand/my-agentic-fleet-mark-moving-on-light.svg" alt="My Agentic Fleet"></picture>My Agentic Fleet</h1> <!-- language-ok: the HTML media feature name -->

**Your own team of AI agents, on your own PC.** You say what you want. It plans the work. It does the work.

Open source, Apache-2.0 · Classification: **Public** · Secure by Design

> **The code is not here yet.** We use My Agentic Fleet inside JQiT first. Then we publish it here.
> Press **Watch** at the top of this page. GitHub tells you when the first release lands.

[See how it works](https://jqit.com.au/products/agentic/) · [Ask for a feature](../../issues/new/choose) · [About JQiT](https://jqit.com.au/)

## In short

| 2 | 1 | 0 |
|---|---|---|
| **Agents you talk to.** The Architect plans. The Orchestrator runs the rest. | **Morning brief a day.** One page says what landed, what is stuck and what needs your yes. | **Files sent to JQiT.** Your files stay on your own PC. |

> **Note:** we run our own company on it every day. We share a part only after we have used it.

## Who it is for

| One agent on your own PC | A full team for a small business | Several units, as you grow |
|---|---|---|
| **You are new to AI beyond chat.** You get one personal agent. It remembers you in plain files you own. **We start here with you.** | **You use AI every day.** You get a team that works while you sleep. A morning brief tells you what happened. | **You run a growing business.** Add a unit for each kind of work. One for code. One for your machines. **Later.** |

## How it works

1. **You say what you want.** Type it or say it. Use your phone, a browser or your PC.

2. **Your agents do the work.** One agent plans. One hands out the tasks. The workers build and test.

3. **You get a morning brief.** One page each morning. It says what landed and what is stuck. It says what needs your yes.

**Your team.** You talk to two agents. They run the rest.

```text
You
└── Architect: your personal agent, and the lead of the entire fleet
    ├── Unit 1: Coding Orchestrator ........... worker 1 · worker 2 · worker 3
    ├── Unit 2: Infrastructure Orchestrator ... worker 1 · worker 2 · worker 3
    └── Unit N: More Orchestrators ............ worker 1 · worker 2 · worker 3
```

- **The Architect** is your personal agent. It keeps its memory safe on your own PC, in files you own. It also leads the whole fleet.

- **The Orchestrator** is always on. It hands each task to a worker and keeps them busy.

- **The workers** each do one task. They build, test and report back.

### How a product is released

A product goes down one road before it is public. Four gates check it on the way. Only the last part of the road is public.

<img src="docs/release/release-road.svg" width="100%" alt="A clockwise loop of thirteen release stages for My Agentic Fleet, coloured by data class. Restricted, red: build, dogfooding, release candidate, unwire. Confidential, orange: Gate 1 declassification scan, synthetic reset. Internal, yellow: Gate 2 declassification scan, Gate 3 quality assurance, release dry run, owner sign-off, Gate 4 secret scanning. Public, green: general availability, post-release feedback. Each stage is labelled human, robot agent or automated. Two red arrows return to the start. A strip below gives each class its audience and where it stops. A dot travels the loop."> <!-- language-ok: the approved text alternative of the picture, one attribute that cannot be split -->

### Your data

| Question | Answer | Why |
|---|---|---|
| Where do your files live? | **On your PC.** | Memory, tasks and your rulings are plain files that you own. |
| Does JQiT get your files? | **No.** | Your files live on your PC. They are not in our cloud. |
| Who sees what you ask? | **The AI you choose.** | Your question goes to that AI. Run a local model, and no question leaves your PC. |
| May an agent act alone? | **Only where you allow it.** | Anything you have not allowed waits for your yes or no. |

## Vision, strategy and roadmap

**Vision.** Any time, anywhere, on any device. One person directs a whole fleet of AI agents.

**Strategy.**

- **It grows with you.** Start with one agent. Add a unit when you need one.

- **It works across AI vendors.** Use Claude or Codex today. Gemini is coming. An open AI model on your own PC is coming too.

- **It is hybrid.** Hybrid means your own PC and the cloud work together.

- **We use good products that exist.** We add only the practice. The practice is the set of rules your agents follow.

- **We use it ourselves first.** JQiT runs on it every day.

| Stage | What it brings | State |
|---|---|---|
| One agent | One personal agent on your own PC. | We start here with you |
| One unit | A full team for a small business, with a morning brief. | Next |
| Several units | One unit for each kind of work. | Later |
| Add the cloud | Cloud hosts join when you need more power. | Later |
| Any time, any device | Your fleet runs all day, across vendors and clouds. | The goal |

## Its own assessment

These sections are the fleet's own Secure by Design check, in the order of our assessment template. Each one is folded. Open the one you need.

<details>
<summary><b>Scope</b></summary>

- **In scope:** the fleet on your own PC. That means the agents, their hands and the brain they call.

- **Handled elsewhere:** the AI vendors and the agent programs. Each is your own choice, under your own terms with that vendor.

- **What we assume:** you run it on a PC you control, with a Windows 11 Pro account of your own.

</details>

<details>
<summary><b>Information classification</b></summary>

- **This repository:** Public.

- **Your fleet's files:** your own class. They stay on your PC.

</details>

<details>
<summary><b>Architecture</b></summary>

**Today.** Every box and flow works today at JQiT.

![How the fleet works today. VS Code reaches the Architect on your own PC by a dev tunnel. The workers run the agent programs Claude Code and Codex. The agent programs reach the AI models over HTTPS.](docs/sbd/architecture-current.svg)

**The target state.** Orange boxes and flows are new. Blue boxes have changed.

![The target state. Your phone or browser signs in at the front door, a Cloudflare tunnel. The agents work in a sealed room on your own PC, a virtual machine. The agent programs reach vendor models over HTTPS, or a local model on your own PC.](docs/sbd/architecture-target.svg)

| Id | Part | What it does | Where |
|---|---|---|---|
| C1 | VS Code | Where you talk to your agents today | Your devices |
| C2 | Architect | Your personal agent, and the lead of the fleet | Your own PC |
| C3 | Orchestrator | Hands out the tasks | Your own PC |
| C4 | Workers | Build, test and report back | Your own PC |
| C5 | Agent programs | The hands: Claude Code and Codex today, Gemini CLI next | Your own PC |
| C7 | Vendor models | The brain you choose | The AI vendor |
| C8 | Phone or browser | Where you approve from anywhere | Your devices |
| C10 | Cloudflare Tunnel | The front door. You sign in first, and your PC opens no port | The front door |
| C11 | Happier screen | See every agent and approve from your phone | Your own PC |
| C13 | Local model | An open AI model, so no question leaves your PC | Your own PC |

The drawings and their sources are in [`docs/sbd/`](docs/sbd/). They are drawn with the jqit diagram engine.

</details>

<details>
<summary><b>Design gate</b></summary>

Every architecture change and every design change passes one gate before it is built. The gate is **AADG**. That means Agentic Architecture Design Governance. It reads each design against the **JQiT Reference Architecture**, our set of design rules.

```text
Architecture change
  Architect proposes ──> you approve ──> AADG reads it
                                           ├── no deviation ──> build
                                           └── a deviation ───> you approve again ──> build

Design change
  Architect designs ──> AADG reads it
                          ├── no deviation ──> build
                          └── a deviation ───> Architect fixes it ──> build
```

A deviation means the design leaves the target state. **Deviations accepted for this repository:** none.

</details>

<details>
<summary><b>How we rate a risk</b></summary>

We use a five-level scale of likelihood and impact, after NIST SP 800-30. Every rating here is a guide, not an audit. The risk before any safeguard is the inherent risk. The risk after the safeguards is the residual risk.

</details>

<details>
<summary><b>Risks and what we do about them</b></summary>

| Risk | Before | What we do about it | After |
|---|---|---|---|
| An agent can make a mistake. | Medium | You set what an agent may do without asking. Tests and a second AI model check its work. | Low |
| A private detail could reach this page by error. | Medium | Every change is scanned for known password patterns. A hit fails the check. | Low |
| Your AI company can change its price or its terms. | Medium | You choose the AI. You can change to another one. An open model on your own PC is coming. | Medium |
| A date can move. | Low | We do not promise a date. We publish a part only after we have used it. | Low |

</details>

<details>
<summary><b>Safeguards</b></summary>

| Safeguard | State |
|---|---|
| Your files stay on your PC | In daily use |
| You set what an agent may do | In daily use |
| Each agent has its own key | In daily use |
| Checked before it lands | In daily use |
| No open door | Coming |
| A sealed room | Coming |

</details>

<details>
<summary><b>Outside parties</b></summary>

The fleet calls the AI vendor you choose, through your own plan or your own API key. Read that vendor's terms. JQiT sits in the middle of none of it.

</details>

<details>
<summary><b>Open items</b></summary>

- The first public release of the code.

- The front door and the sealed room.

- A fully local AI model.

</details>

## Take part

- **Have an idea?** [Ask for a feature](../../issues/new/choose).

- **Found a bug?** [Open an issue](../../issues/new/choose).

- **Have a question?** [Start a discussion](../../discussions).

- **Want to follow along?** Press **Watch**.

<img align="right" width="120" src="docs/sbd/qr.svg" alt="QR code for this repository">

**Licence.** [Apache-2.0](LICENSE). You may use it, change it and share it.

**Names.** The names JQiT and My Agentic Fleet and the JQiT mark belong to JQIT Pty Ltd. The licence does not cover them.

**Links both ways.** Product page: [jqit.com.au/products/agentic](https://jqit.com.au/products/agentic/) · Its first released part: [My Secure by Design](https://github.com/jqit-pty-ltd/my-secure-by-design).

Made in Melbourne by [JQiT](https://jqit.com.au/). Secure by Design. AI to Scale. Enterprise Ready.
