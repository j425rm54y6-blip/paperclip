# Growth Tower

A CEO-led AI company **toolkit**, packaged for [Paperclip](https://github.com/paperclipai/paperclip). It gives you a working team, a workflow and quality standards. It does not come with a business: you choose one, and the CEO sets the company up around it.

The CEO turns the goal into tasks and assigns each one to a specialist: revenue strategy, marketing, sales or cybersecurity. Nothing counts as done until the Quality Director approves it. People make every decision that leaves the company, and people deliver the service.

## Bring your own business

At kickoff the CEO asks what the business sells, to whom, where, and on what budget. The answers fill in the [business-playbook](skills/business-playbook/SKILL.md) skill, a blank template that the whole team works from. You can also fill it in yourself before you import.

Keep the filled-in version private: it will hold your prices, plans and market view.

## The team

| Agent | Title | Reports to | Skills | Owns |
| --- | --- | --- | --- | --- |
| CEO | Chief Executive Officer | Board | business-playbook, paperclip-create-agent, paperclip-converting-plans-to-tasks, para-memory-files, quality-gate | The goal, the plan, delegation, hiring and board updates |
| Revenue Strategist | Chief Revenue Strategist | CEO | business-playbook, revenue-plan, jellykit-toolkit, quality-gate | Business model, packages and prices, forecasts |
| Marketing Lead | Chief Marketing Officer | CEO | business-playbook, jellykit-toolkit, quality-gate | Brand, website, Google Business Profile, reviews, content, the weekly visibility score |
| Sales Lead | Head of Sales | CEO | business-playbook, jellykit-toolkit, quality-gate | Prospects, partners, proposals and the enquiry-to-sale process |
| Cybersecurity Lead | Chief Information Security Officer | CEO | business-playbook, jellykit-toolkit, quality-gate | Accounts, listings, customer data, payments, incidents |
| Quality Director | Director of Quality Assurance | CEO | business-playbook, quality-gate, jellykit-toolkit | The quality and service standards, and every review |

The CEO can hire more specialists, such as a content writer or a customer support agent. Every hire waits for board approval.

## How work flows

```mermaid
flowchart LR
  Board -->|goal and decisions| CEO
  CEO -->|tasks with review stages| Team[Revenue, Marketing, Sales, Security]
  Team -->|deliverable in review| QD[Quality Director]
  QD -->|changes requested| Team
  QD -->|approved| CEO
  CEO -->|updates and approval requests| Board
```

1. The CEO turns the goal into tasks, one owner each, and gives every task a review stage naming the Quality Director. Work that touches tools, customer data, credentials or payments is reviewed by the Cybersecurity Lead first.
2. The owner does the work, checks it against the [quality-gate](skills/quality-gate/SKILL.md) skill and moves it to review.
3. The Quality Director approves it only when every criterion scores at least 4 out of 5, the average is at least 4.5, and nothing is must-fix. Otherwise the task goes back with exact fixes.
4. Agents draft and people approve: publishing, messaging real people, spending money, setting prices and promising dates all need the board.

## Starter work

The **Launch** project:

| Task | Owner | Starts |
| --- | --- | --- |
| Kickoff: agree the business and start the launch | CEO | On import (`todo`) |
| First revenue plan | Revenue Strategist | When the CEO starts it at kickoff |
| Online market audit: who leads the market today | Marketing Lead | When the CEO starts it at kickoff |
| Quality and service standard | Quality Director (CEO reviews) | When the CEO starts it at kickoff |
| Security baseline | Cybersecurity Lead | When the CEO starts it at kickoff |
| Go-to-market plan | Marketing Lead | When the revenue plan and the audit are done |
| Sales playbook: partners and customers | Sales Lead | When the revenue plan is done |

Routines, active on import, in Pacific time:

| Routine | Owner | When |
| --- | --- | --- |
| Weekly operating review | CEO | Mondays 08:30 |
| Weekly visibility report | Marketing Lead | Wednesdays 09:00 |
| Weekly quality audit | Quality Director | Fridays 14:00 |
| Monthly security review | Cybersecurity Lead | 1st of the month, 10:00 |

## Skills in this package

- [business-playbook](skills/business-playbook/SKILL.md): a blank template for the business: the offer, the customers, the market, the service standard, the legal checks and the online playbook.
- [quality-gate](skills/quality-gate/SKILL.md): the rubric, pass bar, self-check and review procedure.
- [revenue-plan](skills/revenue-plan/SKILL.md): a seven-step method and template for revenue plans.
- [jellykit-toolkit](skills/jellykit-toolkit/SKILL.md): which free [JellyKit](https://jellykit.dev/tools) browser tools each team uses, and the data rules. JellyKit is a third-party site, not affiliated with this package or with Paperclip.

## Getting started

1. **Import the company** from a local checkout:

   ```bash
   paperclipai company import ./growth-tower \
     --include company,agents,projects,tasks,skills \
     --target new --new-company-name "Growth Tower"
   ```

   Or straight from GitHub:

   ```bash
   paperclipai company import j425rm54y6-blip/paperclip/growth-tower --ref master \
     --include company,agents,projects,tasks,skills \
     --target new --new-company-name "Growth Tower"
   ```

   Always pass `--include` with every part. Without it, only the company and the agents are imported.

2. **Set the company goal** (goals aren't part of the package):

   ```bash
   paperclipai goal create -C <company-id> --level company --status active \
     --title "<your goal>" \
     --description "<what the business sells, to whom, where, and what success looks like in 90 days>"
   ```

3. **Wake the CEO** to start the kickoff:

   ```bash
   paperclipai agent wake ceo -C <company-id> --reason "Kickoff"
   ```

   The CEO asks the board a few questions first: what the business is, the budget, who carries out the work, and any brand name you already have. Answer them on the kickoff task.

### What the import preview will say

The CEO's skills `paperclip-create-agent`, `paperclip-converting-plans-to-tasks` and `para-memory-files` ship with Paperclip rather than with this package, so the preview may warn that they're missing from the package. They resolve from Paperclip's built-in skills when the CEO runs.

## Customise

- **Name:** use `--new-company-name` to import under your brand. If you don't have one yet, the go-to-market plan proposes options.
- **Adapters:** agents use Paperclip's default local adapter. Set an adapter per agent in `.paperclip.yaml` to use another runtime.
- **Schedules:** routine times and the time zone (Pacific) are in `.paperclip.yaml`. Pause a routine in Paperclip to stop it.
- **Budgets:** set a monthly budget per agent in Paperclip before you leave the company running.

## References

- [Agent Companies specification](https://agentcompanies.io/specification)
- [Paperclip](https://github.com/paperclipai/paperclip)
- [JellyKit tools](https://jellykit.dev/tools)
