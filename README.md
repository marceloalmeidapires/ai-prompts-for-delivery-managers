# AI Prompts for Delivery Managers

A collection of reusable AI prompts for delivery managers: status updates, risk reviews, stakeholder communication and retrospectives. Each prompt is a starting point — adapt the bracketed fields, check the output, and keep the human in charge.

## How to use these prompts

1. Copy a prompt and replace the [bracketed placeholders] with your own (non-confidential) information.
2. Paste it into your AI tool of choice.
3. Review the output before using it: check facts, numbers, names and tone.
4. Save the version that worked, and note what you changed.

> Never paste confidential, personal or client data into an AI tool. Use summaries and anonymised examples instead.

## Prompting principles

- **Give context first:** role, audience, goal and deadline.
- **Ask for structure:** headings, bullets, tables or a word limit.
- **Ask for options:** two or three versions make review faster than one.
- **State what to avoid:** jargon, invented numbers, promises you cannot keep.
- **Review everything:** AI output is a draft, not a decision.

## 1. Weekly status update

```
You are a delivery manager writing a weekly status update for [project/service].

Context:
- Audience: [stakeholders, e.g. service owner and team leads]
- Period: [week of DATE]
- Progress: [what was completed]
- In progress: [what is currently being worked on]
- Blockers: [any blockers and owners]
- Next steps: [planned work for next week]

Write a concise update, maximum 250 words, with the headings Progress, In progress, Risks and blockers, and Next week. Use plain language. Do not invent dates, numbers or commitments that are not in the context above. Flag anything unclear instead of guessing.
```

## 2. Executive summary

```
Summarise the following status notes for a senior executive in 5 bullet points or fewer.

Notes: [paste anonymised notes]

Rules:
- Lead with the decision or action needed, if any.
- Keep each bullet to one line.
- Use plain language, no jargon.
- Do not add facts that are not in the notes.
```

## 3. Risk review

```
You are a delivery manager reviewing risks for [project/service].

Known risks:
- [risk 1: description, likelihood, impact]
- [risk 2: description, likelihood, impact]

For each risk, produce a table with: Risk, Likelihood (Low/Medium/High), Impact (Low/Medium/High), Mitigation, Owner, and Trigger for escalation. Then list the top 3 risks in priority order and suggest one concrete next step for each. Do not invent risks that are not listed above.
```

## 4. Stakeholder message — delay or change

```
Draft a message to [stakeholder group] explaining a delay to [deliverable].

Context:
- Original date: [date]
- New date: [date]
- Reason: [brief, factual reason]
- Impact: [what changes for the stakeholder]
- Mitigation: [what is being done]

Tone: honest, calm and professional. Keep it under 150 words. Include what is being done, what the stakeholder needs to do (if anything), and when the next update will come. Do not blame individuals or other teams.
```

## 5. Meeting notes to action list

```
Turn the following meeting notes into an action list.

Notes: [paste notes]

Output a table with: Action, Owner, Due date, Status. Use only information in the notes. If an owner or date is missing, write "To confirm" instead of guessing. Then list any decisions made, in one line each.
```

## 6. Retrospective

```
You are facilitating a retrospective for [team/project] covering [period].

Context:
- What went well: [points]
- What was difficult: [points]
- Suggestions already raised: [points]

Draft a retrospective agenda for a 45-minute session with: a short opening, three discussion prompts, and a closing that produces at most 3 action items with owners. Then suggest 3 action items based on the context, each with a suggested owner role and a review date. Keep the tone constructive and blameless.
```

## 7. Ticket summary for a user

```
Summarise the following ticket thread for the user who raised it, in plain language.

Thread: [paste anonymised thread]

Rules:
- Maximum 100 words.
- Explain what was done, what happens next, and when.
- No internal jargon or ticket-system terms.
- If the issue is not yet resolved, say so clearly.
```

## 8. SLA report commentary

```
You are a delivery manager writing commentary for a monthly SLA report.

Data (example figures, already verified): [paste verified figures]

Write three short paragraphs: what improved, what needs attention, and what will change next month. Use only the figures provided. Do not invent causes — where the cause is unknown, say so and suggest how to find out.
```

## Quality checklist

Before sending anything AI-assisted:

- [ ] Facts, dates and numbers checked against the source
- [ ] No confidential or personal data in the prompt or the output
- [ ] Tone fits the audience
- [ ] Commitments in the text are real and agreed
- [ ] The output reads as if a person wrote it — because a person reviewed it

## A note on data

This repository contains prompt templates and illustrative examples only. It contains no client names, real project data, personal data or confidential information.

---

*Maintained by Marcelo Almeida Pires — Delivery Manager, IT Operations & Service Delivery.*
