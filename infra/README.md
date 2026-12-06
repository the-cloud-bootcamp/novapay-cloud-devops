# infra/

Your Cloud & DevOps workspace.

## Module 1: the map (no code yet)

Your agent writes, with you:

| File | What it is |
|---|---|
| `INVENTORY.md` | Every NovaPay resource: what it is, who made it (the platform stack or by hand), is it used, dollars per month, and the surprises with their proof |
| `diagram/` | NovaPay as a picture, coloured "in the tool" vs "made by hand" (diagram as code, Mermaid; a PNG if you export one) |

In Module 1 nothing in AWS changes. You only look, prove and recommend.

## From Module 2: Terraform lives here

This folder becomes the home of your Terraform: the code for all of NovaPay, the old payouts server included,
imported without rebuilding anything. Terraform's state (its notebook of what it manages) is kept in S3, never in
this repo. The `.gitignore` already keeps state files and secrets out of Git.

`PLAYBOOK.md` (Module 6) will also live here: the one page Luis signs that says which hand-made changes your drift
agent may put back on its own.
