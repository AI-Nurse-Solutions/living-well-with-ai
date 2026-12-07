---
title: The Procedure Checklist
summary: How to build something with AI when it's new to you. Simple, low-cost, safe, and easy to hand off
tags: [getting started, building, checklist, cost, privacy, database, login, handoff]
last_reviewed: 2026-12-07
sources: []
---

# The Procedure Checklist

**Use this when:** you want to build something with AI and parts of it are new to you: an app, a form, a tracker, some code.

You already know how to do this. Before a procedure, you don't need to know everything the doctor knows. You confirm the order, check the consent, gather supplies, call the time-out, watch the patient, and give report. Do the same here.

**One rule: anyone can stop the line.** If something feels off, stop and ask.

## 1. Confirm the order: what are we doing, and why?

- [ ] What problem am I solving, and for whom?
- [ ] What does "done" look like, in one sentence?
- [ ] How much time will I give this before I stop and rethink?
- [ ] Do we need to build anything? Would a checklist, or a tool we already have, do?

> **Ask AI:** "Do you have enough context to advise me? If not, ask me one question at a time."

## 2. Check consent: am I allowed?

- [ ] **No patient information.** None, even with the name removed.
- [ ] If it's for work, has my employer approved the tool and the project?
- [ ] Do the people whose information I'll collect know, and agree?
- [ ] Who will be able to see it?

No clear yes? **Stop.** Use made-up information until you have one.

> **Ask AI:** "What information will this collect, where will it be kept, and who could see it?"

## 3. Gather supplies: what will it take?

**Cost**
- [ ] Is there a free way, or something I already have?
- [ ] What will it cost each month, and what happens when the free part runs out?

**Where the information lives.** Start at the top. Move down only if you must.

| If you need | Use |
| --- | --- |
| A list just for you | An Excel file |
| A list a few people share | Google Sheets or shared Excel |
| People to send you information | A form that fills a sheet |
| An app where each person sees only their own | A database, such as Supabase |

**Logins.** Will people see different things or change records? Then you need a secure login. Use a ready-made one, such as "Sign in with Google" (the tech word is OAuth). Never build your own password system. **A database or a login means: have someone experienced look before real people use it.**

> **Ask AI:** "Give me the simplest free way and one other way. For each: monthly cost, setup time, upkeep, and whether it needs a database or login."

## 4. Call the time-out: what am I missing?

Everyone stops. Say it out loud:

- [ ] **Right problem?** Is this still what we set out to fix?
- [ ] **Right information?** Nothing private that shouldn't be there?
- [ ] **Right tool?** The simplest one that works?
- [ ] **Right permission?** Do I have a yes?
- [ ] **Way back?** Is there a backup, and can I undo it?

> **Ask AI:** "What are my blind spots? What could go wrong, what would it cost me, and what would make you tell me not to do this?"

Then double-check with a person, or with a different AI. AI can be confidently wrong.

## 5. Do the procedure: one small step

- [ ] Build the smallest piece that works
- [ ] Test it with made-up information
- [ ] Save a copy before every change
- [ ] Don't run or install anything until I understand what it does
- [ ] Keep passwords and keys out of the chat

> **Ask AI:** "Give me one step at a time. Tell me what it does, what I should see, and how to undo it. Wait for me."

Same error three times, or out of time? Stop and ask someone you trust, or the desk if you've been invited.

## 6. Recovery: watch it closely

- [ ] Let one or two people try it, and watch without helping
- [ ] Did it fix the problem in step 1?
- [ ] Check it again in a week. Keep it, fix it, or retire it.

> **Ask AI:** "Act like a tired nurse at 3 a.m. using this for the first time. Where would I get stuck?"

## 7. Give report: could someone take over tomorrow?

People change jobs. Write one page, SBAR style:

- **Situation:** what it is, where it is, who uses it
- **Background:** why it was made, and the choices behind it
- **Assessment:** what works, what's broken, what it costs
- **Recommendation:** weekly and yearly upkeep, what to do next, how to shut it down

- [ ] A second person has their own access. No shared passwords.
- [ ] It isn't tied to one person's private email or credit card
- [ ] Someone else followed the page and it worked

> **Ask AI:** "Write a one-page SBAR handoff so a nurse who has never seen this can run it. Leave out passwords."

---

## Copy and paste this into your AI

    Be my guide for building something I don't fully understand. I'm a nurse,
    not a programmer. Use plain words and explain any tech word.

    My idea: [say it in your own words]

    Take me through these seven steps in order. Ask one question at a time.
    At the end of each step, sum it up in two sentences and wait for my okay.

    1. Order: what problem, for whom, what "done" looks like, how much time.
       Tell me if I don't need to build anything.
    2. Consent: privacy and permission. No patient information. If I don't have
       a clear yes, stop me and use made-up information.
    3. Supplies: the simplest free way first. Tell me the monthly cost, upkeep,
       and whether it needs a database or a login. Prefer tools I already have.
    4. Time-out: tell me my blind spots and what could go wrong. Say "stop" if
       I should not do this, or if someone experienced should check it first.
    5. Procedure: one small step at a time, tested with made-up information.
       Tell me how to undo each step.
    6. Recovery: help me test it with real people and decide: keep, fix, retire.
    7. Report: write a one-page SBAR handoff so someone else can take over.

    If you're not sure, say so. Don't guess. Start with step 1.

## Related

- [Why We Do This](../WHY.md)
- [Living Well with AI](living-well-with-ai.md)
