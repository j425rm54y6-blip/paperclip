---
name: quality-gate
description: Growth Tower's quality standard - the rubric, pass bar, author self-check and review procedure that every deliverable goes through before it counts as done. Use it to check your own work before you submit it, and, as the Quality Director, to review anyone's work.
---

# Quality gate

Nothing counts as done until it clears this gate. The bar is simple to say and hard to meet: **would a top expert in this field put their name on it, and could the reader act on it today?**

## The rubric

Score each criterion from 1 to 5.

| Criterion | 5 looks like | 3 looks like |
| --- | --- | --- |
| **Fit to the brief** | Answers exactly what was asked, for the stated customer and goal, and meets every item in the definition of done | Covers the topic but misses part of the brief or drifts into other work |
| **Accuracy and evidence** | Every fact is right and sourced, every number recomputes, and every assumption is labelled with a confidence | Mostly right, but some claims are unsourced or some figures don't add up |
| **Completeness** | Nothing a reader needs is missing: edge cases, risks, costs, owners and dates are all there | The main path is there; the gaps would cause questions or rework |
| **Clarity** | A busy reader understands it in one pass: plain words, short sentences, the conclusion first | Understandable with effort; padded, jargon-heavy or badly ordered |
| **Actionability** | Clear next steps with owners, dates and success measures; ready to approve or use as is | Good analysis, but the reader still has to work out what to do |
| **Craft** | Polished: consistent formatting, correct spelling and grammar, assets checked at real size, no placeholders | Usable but rough: typos, inconsistent formatting, leftover notes |
| **Safety and compliance** | Follows the law, platform rules, the company guardrails and the service standard; no secrets or personal data exposed | A minor risk or a missing disclosure that is easy to fix |

Scores of 2 or 1 mean the work fails that criterion outright: wrong, missing or unsafe.

## The pass bar

Approve only when all three are true:

1. Every criterion scores **4 or more**.
2. The average is **at least 4.5**.
3. There are **no must-fix items**.

## Severities

- **Must-fix:** anything wrong, unsafe, non-compliant, misleading, or missing from the definition of done. Blocks approval.
- **Should-fix:** a real weakness that doesn't block on its own. Three or more should-fix items in one deliverable count as one must-fix.
- **Nit:** polish. Never blocks.

## Author self-check (before you move a task to `in_review`)

1. Reread the brief and the definition of done. Tick off each item against your deliverable.
2. Check every fact and link, and recompute every number.
3. Read it as the intended reader, from top to bottom, on the device they'll use.
4. Run the extra checks below for your type of work.
5. Score yourself honestly with the rubric. If any criterion is under 4, fix it before you submit.
6. In your hand-off comment, give a short summary, where the deliverable is, and anything the reviewer should look at closely.

## Review procedure (Quality Director)

1. Read the brief, the definition of done, and the whole deliverable, including every attachment and work product.
2. Verify; don't trust. Recompute numbers, open links, test claims you can test and read every word a customer will see.
3. Score each criterion and list findings by severity, each with where it is and what fixed looks like.
4. Pass: set the task to `done` with the review comment. Fail: set it to `in_progress` with the review comment. Paperclip returns it to the author.
5. On a resubmission, check every listed fix, and look again at anything the changes touched.

### Review comment template

```markdown
**Verdict:** Approved | Changes requested

**Scores:** Fit _/5 · Accuracy _/5 · Completeness _/5 · Clarity _/5 · Actionability _/5 · Craft _/5 · Safety _/5 · Average _

**Must-fix**
1. Where: what's wrong. Fixed looks like: ...

**Should-fix**
- ...

**Nits**
- ...
```

## Extra checks by type of work

**Revenue plans and pricing**
- Recompute the funnel, unit economics, break-even and every total. Check the three cases are internally consistent.
- Every market figure has a source; every assumption has a confidence and a way to test it.
- Prices respect the market evidence and are never below cost to drive competitors out.

**Marketing assets and plans**
- Every claim is true and provable. No invented reviews, testimonials, statistics or endorsements.
- Assets are checked at their real size and on a phone; text passes contrast checks; images carry no stray metadata.
- Each platform's rules are followed. Google Business Profile details are truthful: real address, real service areas, the real business name with no added keywords.
- Copy in every language reads naturally and respectfully. Flag translations for a fluent speaker to check before they are published.

**Sales material**
- Only approved prices and terms appear. Figures are checked twice.
- Prospect lists use public business information only, with the source of each contact route.
- Every outreach message identifies the company, has an opt-out where the law requires one, and is personal, not a blast.

**Security and privacy documents**
- Every control has an owner, a deadline and a way to verify it.
- No real secrets, and no personal data beyond what's needed, appear anywhere in the task.
- Plain language a non-expert can follow.

**Anything about the service itself**
- Nothing contradicts the service standard in the business-playbook skill.
- Claims about the service are no bigger than the job log can prove.
- Copy for people in a hard moment, such as grief or illness, is gentle, simple and free of sales pressure.
