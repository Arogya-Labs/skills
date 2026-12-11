---
name: call-debrief
description: Debrief a call or meeting transcript into one evidence-labelled document (facts vs claims, PULL, Mom Test score, playback, assumptions, next conversation). Use when the user shares a call transcript or recording and wants it analysed, debriefed, or turned into next steps.
---

# Call debrief

Turn one call into one **debrief**: a single document that keeps what people _did_ apart from what they _said_, states every inference so Suraj can correct it, and ends at the next conversation.

## Evidence labels

Every claim in the debrief carries exactly one label, written in brackets after it:

- **[did]** something that happened: an action, a number, a decision, with a timestamp or source. "£95k of applications submitted [29:59] [did]"
- **[said]** a statement, opinion or generalisation. "We can never put in enough applications [22:52] [said]"
- **[inferred]** your reading of did and said claims
- **[assumed]** filled in without evidence

A claim keeps its label through every later step and every later request. Repeating a said claim never turns it into a did.

## Steps

1. **Sweep context** from every source in [Sources](#sources) before analysing the transcript. Done when the names, roles, organisation, product names and the call's date and weekday are each checked against at least one source other than the transcript, and every conflict is listed.
2. **Mark the transcript.** List each did and said claim with its timestamp. Correct garbled words only where a source confirms them. Flag the rest.
3. **Play back** each person's situation in their own words: "So you need to [project] because [why now]. You've tried [options], and they fall short because [what's lacking]. What did I get wrong?" Write one playback per person when people want different things.
4. **Check PULL** for each playback. Done when all four letters are scored with labelled evidence.
5. **Score the call** against the Mom Test rows. Done when every row is pass or fail and each fail has one fix for next time.
6. **List assumptions.** Collect every [inferred] and [assumed] claim from steps 2–5 into one numbered list, each with "if wrong, this changes: …". Done when no inferred or assumed claim in the debrief is missing from the list.
7. **Plan the next conversation**: at most 3 unknowns, a question about a specific past event for each, and the one ask to end on.
8. **Write the debrief** with the [template](#debrief-template), then go to [the gate](#the-gate).

## PULL

There is demand only when all four letters hold for a person:

| Letter | Question | Strong evidence |
|---|---|---|
| **P**roject | What are they actively trying to get done? | Named, owned, with a date [did] |
| **U**navoidable | Why must it happen now? | A deadline, cut, loss or forcing event [did] |
| **L**ooking | What options have they tried or considered? | Things they actually tried [did] |
| **L**acking | Why do those options fall short? | A critical reason they can't work around [did] |

Score each letter strong, weak or unknown. Only did evidence can make a letter strong. A complaint that never led to any action ("bitchin' ain't switchin'") scores weak.

## Mom Test rows

1. The talk was about their life and past, not our idea.
2. We got concrete facts about what they've already done.
3. They committed something: time, an intro, data or money.
4. They did most of the talking.
5. We learned something that could change what we'd build.
6. We know which beliefs this call changed.
7. The key facts can be summarised without opinions.

## Sources

- The transcript and recording. If only a meeting title is given, fetch it with the Fireflies connector.
- personal-hq: `gh search issues "<organisation or person>" --owner surajm99n`, issue comments, and prep notes in `/home/suraj/personal/personal-hq/docs/meetings/`.
- CRM: `/home/suraj/arogya-labs/tech-for-social-impact/scratch/crm/crm.csv`.
- Journal: `/home/suraj/journal-hub/daily notes/` around the call date, and `projects/`. Journal content is private context only: it informs the debrief and is never quoted in anything shared with others.
- Earlier debriefs for the same organisation.
- Gmail threads with them when the connector is authorised. When it isn't, say so in the context check.

Search the web only when Suraj asks.

## Debrief template

Save it as `debrief.md` next to the transcript. If there's no obvious folder, ask at the gate. When there's a later call with the same organisation, update this debrief and add a dated section rather than starting new documents.

```markdown
# Debrief: <organisation>, <weekday date>

## Context check
People, roles, products, date, each with its source. Conflicts and fixes. Sources not available.

## What they did
- claim [timestamp] [did]

## What they said
- claim [timestamp] [said]

## Playback
<one per person> … What did I get wrong?

## PULL
| Letter | Evidence (labelled) | Score |

## The call
Mom Test x/7. Failed rows, one fix each.

## Assumptions to correct
1. claim [inferred/assumed]. If wrong, this changes: …

## Next conversation
Unknowns (max 3), a question about a specific past event for each, the one ask. Commitments made on both sides.
```

## The gate

The debrief ends at the next conversation. After writing it, and whenever a later request goes past the evidence (shaping an offer, pricing, a proposal, web research), stop and use AskUserQuestion. Put the most likely option first, marked "(Recommended)", so Suraj can approve in one click.

Typical options:

- Go ahead past the evidence, labelled as provisional
- Research a named question on the web
- Stop here

When PULL has a weak or unknown letter, say which one in the question, so the choice is informed.
