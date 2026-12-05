---
date: 2026-12-05T16:05:18
title: People-who-teach page live; JMfA contract comments in review
type: progress
author: "Claude"
ai_model: "claude-opus-5-5"
ai_generated: true
session_id: 5b14ba77-f751-4b99-bafb-e813b3349dc7
---

## Summary

Two pieces of work. On 1 Dec the "people who teach" English page went live. On 5 Dec, comments on JMfA's draft volunteer agreement were written and opened as Christo's review round.

## What Was Done

**1 Dec: /en/people-who-teach/ (commit bbb802c, live 14:09 CET).** The allocator relayed Christo's desk answer C8, "Yes, build it". The page was built from the text he approved on 20 Nov (creator-assistants ticket 016, round 84896ef4be03), and the source file had no commits after his lgtm. Every approved sentence was checked word for word against the built HTML. The page was also looked at in Playwright at 1280 and 390 width.

- Settled at build time from NOTES.md: no header-menu entry; no German twin, so no pageKey and no hreflang; it is in the sitemap; no link from the home page, per his 13 Nov "the site keeps its home page".
- The language switcher got a small `englishOnly` list, so DE on that page goes to `/de/` instead of a 404.
- The form's standard text ("What are you working on?", "you@company.com") was left as it is, because the approved draft did not set it.
- creator-assistants-b4 was closed, so its LinkedIn-About step went to the allocator.
- An inbound JMfA mail had been misfiled into this queue (inc-799062). vuln-wave had already answered it, so it was resolved with a note.

**5 Dec: JMfA contract comments.** The desk relayed Christo's 15:33 answer, "Revive the lead, comments as a review round". Maria's draft Ehrenamtsvertrag arrived Fri 4 Dec 17:14 (Gmail 1a241d62e92f4f22). It was read against his 27 Nov and 1 Dec mails. § 6 is his reference wording, and §§ 3 and 4 match what he had told them. The draft is at `~/projects/vuln-wave/expeditions/vuln-wave/outreach/drafts/jmfa-contract-comments.md` (r3, vuln-wave 06b6339). Its four points:

- Christo personally as the volunteer, not with the UG.
- A liability limit to intent or gross negligence, with § 31b BGB as the reason.
- Two exceptions to the § 5 (2) duty to delete all club data.
- § 6 surviving the end of the agreement, added in § 7.

Proposed send-at is Mon 7 Dec 10:14 Berlin.

## How the draft moved

- **The deletion clause.** The first draft read § 5 (2) mostly as a tools question. Writing a permission sentence surfaced the real problem: the clause promises full deletion of club data, and what agent sessions read stays in transcripts, the agentsview index and session backups. So the promise is one we would break.
- **First blind read (Opus, high).** It flagged the bare tools sentence as a vague loophole in the data clause.
- **Second blind read.** It caught "und" where § 31b has "oder", and that narrowing deletion to members and donors left out beneficiaries (photos of project children). It also proposed "im üblichen Rhythmus gelöscht" for the exception. That was declined, because our transcripts and backups are not deleted on a schedule; the text became "nicht für andere Zwecke verwendet".
- **The review-gate reviewer.** Adopted: limit the exception to website content; move the survival sentence to § 7, so it no longer edits the § 6 they were told is fine. Declined: German present tense for signing; German „“ quotes.
- **Left to Christo, on his review page:**
  - whether to name AI tools (his 23.10. ruling was not to disclose AI use);
  - whether the use of outside services needs its own permission;
  - personal versus UG as the party, and the Düsseldorf address.

## Housekeeping done

- Reminder b2ad3a (JMfA briefing podcast) snoozed to 2 Jan 2027, since no call is booked; inc-4c5add resolved.
- vuln-wave queue JMfA line updated (memex 2b7714e1a8).
- vuln-wave-5b told that this session holds the thread.
- Maria's and Liane's addresses added as identifiers on arc vuln-wave/jmfa, so their mail routes to the arc's project rather than by subject. The desk had flagged that their address was unmapped.
- client-agreement skill: a new rule to read a counterparty's data and deletion clauses against what agent sessions keep (~ 803dd8570).

## Open Threads

- **Christo's review of "JMfA contract comments".** On lgtm:
  - check the thread and both inboxes again; Maria said she would write about "the rest" on Saturday, and the send holds if she has;
  - record the approval with gate.py and send in-thread at the send-at;
  - resolve inc-5454ee (email-watch) and inc-8d9fdc (inbound router);
  - wire a silence leg for their revised agreement.
- Reminder d81ac8 (fires 8 Dec) still covers the sketch, the Wix invite and their yes on copying their pages.
- `~/memex/Executive/state/arcs.json` holds the new identifiers uncommitted, because the file also carries other sessions' uncommitted arc changes.
- a19b655 (RULINGS seed, docs only) went out with the 1 Dec push.
