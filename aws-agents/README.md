# aws-agents/ (from Module 5)

Empty for now. From Module 5 your agents that **live in AWS** go here.

| Module | Agent | Woken by | What it does |
|---|---|---|---|
| 5 | `staging-builder` | A pull request labelled `staging` | Plans a staging copy of NovaPay, comments the plan and the cost per day, builds it after `/approve`, removes it when the PR closes |
| 6 | `drift-fixer` (brain = `.claude/agents/drift-watcher.md`) | A change made by hand in the console | Shows the difference, names who did it, puts security settings back through code, opens a PR for the rest |

Each one is a small Python program using the **Claude Agent SDK** (the engine of Claude Code as a library). It loads
the same agent files and skills you use in this repo. It runs as an AWS Lambda function that sleeps until something
happens.

The Module 5 lessons give you the starter files for this folder and the command that ships an agent to AWS. You will
also need the $10 Anthropic API credit announced in Module 1.

The same idea works on Azure (Functions + Event Grid), Google Cloud (Cloud Run + Eventarc) and Oracle Cloud
(OCI Functions + Events).
