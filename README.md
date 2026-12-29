# NovaPay — AI-Agent-Driven Infrastructure Assessment on AWS

**Role:** Infrastructure & Operations Engineer · **Stack:** AWS · Claude Code · AI agents · AWS Systems Manager ·
CloudWatch · Linux · Git/GitHub

![Solution architecture](Solutionarchitecture.png)

## The problem
A payments platform deployed in my own AWS account, in an engagement based on a real fintech scenario: a serverless app (API Gateway,
Lambda, DynamoDB, S3) plus one legacy EC2 server that pays the merchants every evening. No documentation, no inventory,
and the previous admin was gone. The ask from the engineering lead: "Tell me what we have."

## What I did
- Directed a team of AI agents (Claude Code), each defined as a file in `.claude/agents/`, and wrote the agent's
  memory (`CLAUDE.md`) with the rules: read only, never print a secret, plan first and wait for my OK.
- Had the `infra-engineer` agent assess the legacy server through AWS Systems Manager (SSM Run Command: no passwords,
  no SSH keys) and the serverless side in CloudWatch (Lambda metrics, logs, alarms).
- Reviewed every plan before approving it, and checked every finding myself.
- Had a second, independent `security-reviewer` agent review the runbook.

## Results
- **6 operational risks found** and each one matched to a row of the platform's status page:

| # | Risk | Evidence | Impact |
|---|---|---|---|
| 1 | Disk 93% full (a debug log that never stops) | `df -h` through SSM | When it fills, the payouts stop |
| 2 | Payouts job scheduled twice | two timers in `/etc/cron.d` | Merchants paid twice: [$ amount] over [N] evenings |
| 3 | SSH open to the internet with root login, and an old admin page on port 8081 with a default password | security group + `sshd` settings | Anyone could try to get in, or change where payouts go |
| 4 | Backups stopped [N] days ago, and none ever left the server | backup folder + empty backups bucket | No way to recover the data |
| 5 | The API has no alarm | CloudWatch alarms | If checkout breaks, nobody is told |

- **Incident runbook:** `RUNBOOK.md`, one card per risk (symptom, how to confirm, safe fix, how to verify, who to call),
  validated by a second, independent security-review agent.
- **Prioritized remediation plan:** `FINDINGS.md`, one page for the engineering lead, ordered by risk, in business terms
  (money, customers, data).

## Evidence
| What it shows | Screenshot |
|---|---|
| The agent's plan and my approval | ![plan](01-plan-and-go.png) |
| The agents and CLAUDE.md in the repo | ![agents](02-agents-and-claude-md.png) |
| The read-only commands on the legacy server through SSM | ![ssm](03-ssm-commands.png) |
| The inventory and a runbook card | ![runbook](05-runbook-card.png) |
| The findings next to the status page | ![findings](06-findings-and-status.png) |

## How it works
1. The platform runs in my AWS account (one CloudFormation stack).
2. The agent gets its own limited AWS identity, read only.
3. I give the `infra-engineer` agent the assessment, review its plan, then approve it.
4. I review the inventory, the runbook and the findings, and commit them.

## What I learned
- [Mapping a server nobody documented:** Read-only comes first, and the numbers have to add up. My agents mapped the old payouts server through AWS Systems Manager, with no SSH and no keys, and the only action was starting the server. The disk was 93% full from a 5.6 GB debug log, and the obvious suspect was a cron job writing to it every 10 minutes. But that job adds only about 0.5 MB a day, so it couldn't explain the size. The runbook now says to find the real cause before trimming anything.]
- [Writing a runbook with AI agents:** The agent that writes should never be the one that checks. A second, read-only agent reviewed the runbook for security risks, and it came back stronger: every change now waits for a named approval, sensitive output is masked, and a backup copy is verified before anything is deleted. A runbook is written for someone half asleep at 2 a.m., so the safe path has to be the obvious one.]
- [Reporting to a manager:** A finding only matters when it says what it costs. "Two cron files run at 18:00" is a detail. "Bean & Bloom was overpaid $1,324.71 in 7 days" is a decision. I put five findings on one page in order of risk, each tied to a row on the status page and to the runbook card that fixes it.]

---
[Vincent Woods] · [(https://www.linkedin.com/in/vincent-l-woods/)] · [https://medium.com/@vwoods227/five-security-gaps-five-approved-changes-zero-outages-hardening-a-payments-platform-with-ai-8fc88d765b5e]

Built hands-on during the AI Agents Bootcamp (The Cloud Bootcamp).
