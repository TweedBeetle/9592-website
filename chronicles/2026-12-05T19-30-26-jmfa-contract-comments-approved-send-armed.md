---
date: 2026-12-05T19:30:26
title: JMfA contract comments approved, Monday send armed
type: progress
author: "Claude"
ai_generated: true
ai_model: "claude-opus-5-5"
session_id: 5b14ba77-f751-4b99-bafb-e813b3349dc7
---

## Summary

Christo reviewed the JMfA contract comments in two rounds and approved round 2 at 17:23. The reply sends by itself on Mon 7.12. at 10:14 Berlin, through a LaunchAgent one-shot, unless Maria or Liane writes first.

## What Was Done

- **Round 1 hand-over (16:52, phone).** He left no notes. He accepted reviewer P1 (check what the build sends to outside services, and keep personal material out of tools that keep copies). On P2 he asked "What difference does this make?" about whether the Düsseldorf address works for notices to him personally.
- **P1, worked through.** I traced where their material goes: their published WordPress pages (public), a shared folder for new texts and photos, their own Wix account, and pictures of the published site for the case study. The real exposure was their photos, some of which show project children: anything an agent opens stays in session transcripts, the agentsview index, ~/session-backups and Time Machine. r4 of point 3 therefore commits to a working rule instead of an exception. Christo uploads their photos into their Wix account himself, from a folder excluded from Time Machine, and deletes the local copies at the end. Agents never open the photos and take no screenshots of unpublished pages that show them. The deletion exception now covers only copies of texts for the site and pictures of the published site. The rule is in the vuln-wave queue's JMfA line (memex 5abba0ee6f, e311717ec7), and the draft's claims line names it (vuln-wave ad4e7a8).
- **P2 answered on a card:** hardly any difference, because § 7 allows text form and everything runs by email. The line stayed.
- **Reviewer on r4.** One new finding went to him as a proposal: whether to also ask their board's permission for the tools used on the texts. My card's pick was no (his 23.10. ruling; point 3 already says copies of texts stay in those tools). The other findings I declined with reasons.
- **Round 2 lgtm (17:23)**, with that proposal left untouched, so the text goes out as written. I recorded his approval with gate.py (hash 471f3c18264f78a4, send-at 2026-12-07 10:14). The timing and claims check passed.
- **Send armed.** LaunchAgent com.9592.jmfa-contract-send fires Mon 09:45. Its work order is vuln-wave outreach/drafts/jmfa/send-2026-12-07/WORK-ORDER.md (vuln-wave d80d43f, dabf930), and it runs spawn_with_retry with an Opus medium worker.
  - The worker does a full pre-flight across the thread and both inboxes, in:anywhere, our own side included. It sends at 10:14 in thread 1a21d514dca44673, as a reply to 1a241d62e92f4f22.
  - After a send, it stamps SENT in the draft, resolves inc-5454ee and inc-8d9fdc, arms a silence-leg reminder for 10.12. and updates the queue line.
  - On a hold, it writes HOLD.md and emits a P1. The wrapper exits 0 only on SENT or HOLD.md, otherwise deadman a0c720 pages at 12:15.
  - A dry run with a no-op prompt passed, but took 11 minutes to become ready at load ~890. That is why the fire is at 09:45, and the allocator was told.
- **Allocator.** GO #3478 (build people-who-teach) turned out to be stale; the page has been live since 1 Dec, and the GO is void. The session was moved to christo@9592.tech (acct 2).
- **Housekeeping.** The JMfA identifiers in arcs.json are now committed as this session's hunk alone (memex e15f0864a7).

## Open Threads

- Mon 7.12. 10:14: the send. Check for SENT in the draft header or HOLD.md, and deadman a0c720 at 12:15.
- Reminder d81ac8 (8.12.) still covers the sketch, the Wix invite and their yes on copying.
- Their revised agreement is expected after the send. The worker arms the silence leg (10.12.).
