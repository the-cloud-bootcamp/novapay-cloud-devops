# NovaPay · Cloud & DevOps

**AI Agents Bootcamp · Track 2 · The Cloud Bootcamp**

> NovaPay is a fictional fintech created for this bootcamp. The AWS account, the app and the work are real.

## Your story

Imagine your first days working in the **Cloud & DevOps team** at NovaPay, a payments company in Austin, Texas, for
small businesses like **Bean & Bloom Coffee**. You join as a senior member of the team.

NovaPay's core was deployed by a platform tool that nobody here maintains (a CloudFormation stack called `novapay`).
The old payouts server, its firewall and a few extras were **made by hand** in the console. Nobody knows exactly
what exists, what it costs, or how to rebuild it. And your repo is empty.

Your manager is **Luis Ortega, Cloud & DevOps Lead**. His motto: *"If it isn't in code, it doesn't exist."* His
first request:

> "Tell me what's really in this account, what's in code, and what it costs."

You will not do this work alone. This repo comes with a **team of AI agents**, each one a file in `.claude/agents/`.
You give them the job, they do the work in front of you, and you make the calls.

## The six modules

| Module | NovaPay asks | Your agents do | What you SEE |
|---|---|---|---|
| **1 · Map what exists** | Luis: "What's really here, what's in code, what does it cost?" | `cloud-engineer` (read only) lists everything NovaPay, draws it coloured "in the tool" vs "made by hand", writes `infra/INVENTORY.md` with $/month and the surprises it found | Your account as a picture; the surprises proven one by one |
| **2 · Everything into Terraform** | Luis: "If it isn't in code, it doesn't exist." | `terraform-engineer` writes Terraform for all of NovaPay, old server included, imports it until the plan says "No changes", then fixes problems in code | "No changes"; then a fix made only through code; the app still running |
| **3 · A simple pipeline** | "Every change goes through the same door." | `pipeline-engineer` builds GitHub Actions: pull request → plan as a comment → merge → apply | The pipeline green; the plan as a PR comment |
| **4 · The bill** | Rachel (CFO): "Why did it go up?" | `finops-analyst` finds the waste, `cloud-engineer` proves it is unused, `terraform-engineer` removes it through the pipeline; a hook blocks direct deletes | The waste table with dollars; the Cost row green |
| **5 · Staging on request** | Alex: "A copy of NovaPay to test tips." | An agent in AWS (`staging-builder`) wakes up when a pull request gets the `staging` label and builds a copy after your `/approve` | A second NovaPay with a STAGING banner, born from a label |
| **6 · The drift fixer** | Someone changed production by hand | An agent in AWS (`drift-fixer`, brain = `drift-watcher.md`) sees the console change, puts security settings back through code at once and opens a PR for the rest | The DRIFT badge red, then green; a PR naming who did it |

What you see here on AWS works the same way on Azure, Google Cloud and Oracle Cloud: only the service names change.
Terraform itself works on all four.

### Portfolio lines

| Module | Portfolio line |
|---|---|
| 1 | NovaPay: Mapping and Costing a Serverless AWS Account and Its Hand-Built Legacy Server with AI Agents using Claude Code |
| 2 | NovaPay: Bringing a Serverless App and a Legacy Server into Terraform with AI Agents using Claude Code |
| 3 | NovaPay: A Terraform CI/CD Pipeline on GitHub Actions Built with AI Agents using Claude Code |
| 4 | NovaPay: Cutting Cloud Waste through a Terraform Pipeline with a Team of AI Agents using Claude Code |
| 5 | NovaPay: On-Demand Staging Environments Built by an Event-Driven AI Agent on AWS after Human Approval, Built with AI Agents using Claude Code and the Claude Agent SDK |
| 6 | NovaPay: An Autonomous Drift-Fixing AI Agent on AWS that Restores Hand-Made Changes through Code, Built with AI Agents using Claude Code |

## What is in this repo

| Path | What it is |
|---|---|
| `POLICY.md` | NovaPay's rules for AI agents. Every agent reads it first |
| `.claude/agents/` | Your team: `cloud-engineer`, `terraform-engineer` (Module 2), `pipeline-engineer` (Module 3), `finops-analyst` (Module 4), `drift-watcher` (Module 6) |
| `.claude/skills/` | Saved recipes: `novapay-cli` (the helper command), `account-map` (list, colour and price an AWS account) |
| `.claude/settings.json` + `.claude/hooks/guard.py` | The guard: blocks the few commands an agent must never run |
| `infra/` | Module 1: the inventory and the diagram. From Module 2: your Terraform |
| `.github/workflows/` | Your pipeline, from Module 3 |
| `aws-agents/` | Your agents that live in AWS, from Module 5 |
| `CLAUDE.md` | **Not here yet.** Your agent writes it in Module 1: it is the agent's memory of this project |

## Before you start (once, in the Module 1 lessons)

1. **Launch Stack.** Click the Launch Stack button in the lesson. It creates NovaPay in your AWS account (stack name
   `novapay`, region `us-east-1`), the agent's own user `novapay-agent` with its limited permissions, and a **$50
   budget with a hard stop**.
2. **Copy the agent's key.** In the stack's **Outputs** tab, open the link to the secret `novapay-agent-key` in
   Secrets Manager and click **Retrieve secret value**.
3. **Put it in HQ.** In AI Workforce One HQ, open **Team Secrets** and add `AWS_ACCESS_KEY_ID` and
   `AWS_SECRET_ACCESS_KEY` (as secrets) and `AWS_DEFAULT_REGION` = `us-east-1` (as a variable).
4. **Restart the HQ session.** Secrets only reach the session when it starts.
5. **Install the helper.** In the session: `curl -fsSL https://novapayus.com/install.sh | bash`, then
   `novapay status` to see NovaPay's address.

No Terraform in Module 1: you only look. Terraform arrives in Module 2.

## How to start

1. On GitHub, click **Use this template** → create your own copy of `novapay-cloud-devops`.
2. Create a GitHub token limited to that one repo and add it to HQ Team Secrets as `GH_TOKEN`. Restart the session.
3. In your HQ session, ask the agent to clone your repo into your home folder (`~/novapay-cloud-devops`).
4. **Connect your repo's agents to HQ** (once): ask the agent to run `bash ~/novapay-cloud-devops/setup.sh`, then click **Restart**
   on the session. Why: HQ starts Claude Code in your home folder, and Claude Code reads agents, skills and the guard
   from the folder it starts in or from `~/.claude`. The script links this repo's `.claude/agents`, `.claude/skills` and
   the guard hook into `~/.claude`, and installs the GitHub CLI (`gh`) if it is missing. After the restart, `/agents`
   lists your team.
5. Open `.claude/agents/` together and read `cloud-engineer.md`: this is the job description your agent reads every time.
6. Make your first request (type it, or dictate it with Wispr Flow):

> Use the cloud-engineer agent. Read POLICY.md, then write a CLAUDE.md for this repo that explains NovaPay, my team
> and how we work. Plan first and wait for my OK.

## The Module 1 project: "Map what exists, and what is in code"

1. **Your repo, your agents, the agent's memory.** Clone the repo, read the agent files, let the agent write
   `CLAUDE.md` with `POLICY.md` in mind.
2. **Look at NovaPay.** `novapay status`, open the address and the `/status` page. Note the amber and red rows.
3. **Read the account, plan first.** Ask `cloud-engineer` for a read-only plan to list every NovaPay resource with
   the AWS CLI (the `account-map` skill): the website, the API, the functions, the tables, the buckets, the event
   bus, the alarms, the old server, its firewall and its disks.
4. **In the tool or made by hand?** For each resource: is it owned by the `novapay` stack, or was it made by hand?
   Use the stack's resource list and the `managed-by` tag.
5. **The price.** A dollar-per-month estimate for each resource, in plain words.
6. **The picture.** A diagram in `infra/diagram/`, coloured "in the tool" vs "made by hand".
7. **`infra/INVENTORY.md`.** The table, the total per month, and **the surprises**: each one proven (show it, do not
   just say it) with a recommendation. **You** decide what gets fixed first.
8. **Save your work.** The agent commits and pushes to your repo, explaining each Git step.

**Done means:** `CLAUDE.md`, `infra/INVENTORY.md` and the diagram are in your GitHub repo, every surprise has its
proof, and nothing in AWS was changed. (In Module 1 the guard keeps your agents read-only: it blocks any AWS command
that changes something. It is switched off from Module 2, when changes start going through Terraform.)

**Looking ahead:** in Module 2 everything, old server included, goes into your own Terraform.

## If you get stuck

- Press **Esc** to stop the agent at any time (stuck, slow, wrong direction). Then ask again or correct it.
- To start fresh, create a **new session in HQ**. Your repo and files are still there.

#GoForIT
