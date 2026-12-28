# Booking page and engine audit, 28 October 2026

Scope: the public booking page (`call/index.html`, `assets/book.js`), the engine (`lib/booking.js`, `api/slots.js`, `api/book.js`, `api/call.js`, `api/reminders.js`) and the settings side in Mail HQ (`src/lib/booking.ts`, `src/app/api/booking/route.ts`). One read-only code pass plus live checks: slots endpoint, page, redirects, the eight configured links, Google service-account delegation for every scope the engine uses (calendar read and write as hayat@, Gmail send as hayat@ and clara.hawkins@, Gmail read), freeBusy on all four calendars (no errors), and the real bookings on the calendar (Meet links present, Clara's reminders firing).

Google wiring verified live on 28 Oct 2026: every token minted, every calendar readable, Meet links on real bookings, reminders r1/r2/r3 sent on the Robert van Biljon call.

| # | Severity | Finding | Status |
|---|---|---|---|
| B1 | critical | Two guests racing for one slot both passed the slot check and both got an event; nothing locked the insert. | fixed: the event is inserted without the guest, a racing earlier event makes ours lose and be deleted (409 to the guest), only then is the guest added, which is what sends the invitation |
| B2 | high | Every slot request read up to 100 confirmation mails from Hayat's mailbox in parallel; a Gmail rate limit took the whole page down ("The diary is not answering"). | fixed: capped at 40 and a failure is ignored instead of killing the slot list |
| B3 | high | A fully booked horizon (200 with zero slots) showed the outage message instead of "no times". | fixed |
| B4 | high | After a 409 the widget wiped the typed form and kept the taken time selected, so it resubmitted into another 409. | fixed: time dropped, message kept, form values restored |
| B5 | high | Switching a link off in Mail HQ silently served the default link's hours to anyone on that URL. | fixed: Mail HQ answers inactive, engine returns no slots, page says "not taking bookings" |
| B6 | medium | Clara's reminders were fixed at booking time; a meeting Hayat moved was reminded at the old time. | fixed: due times come from the live event start every tick |
| B7 | medium | The Meet link can lag the insert; when absent the confirmation and reminders promised a link that never came. | fixed: the event is read once more; honest copy when the fallback path has no link |
| B8 | medium | An invalid guest time zone threw after the event was already created: invite out, no confirmation, no reminders. | fixed: validated before anything is written |
| B9 | medium | The link's intro line (set in Mail HQ) was never shown on the page. | fixed |
| B10 | medium | A link saved with only the personal Gmail calendar ticked dropped hayat@ from the busy check. | fixed: the host's primary is always included |
| B11 | medium | Fallback copy promised "the link follows by email" with nothing that sends it. | fixed: "Hayat will send the Google Meet link" |
| B12 | medium | Widget re-rendered the whole frame on every change, losing keyboard focus; day buttons were unlabelled for screen readers. | fixed: focus restored, aria labels and pressed state |
| B13 | medium | Page sold "a call with Georgina" while the invite, Meet and confirmation are Hayat's and reminders are Clara's. | fixed: copy says Georgina sets it up, the call is with Hayat Amin |
| B14 | medium | Honeypot field named `website` was autofilled by password managers, locking real guests out with "Network hiccup". | fixed: nonsense field name; a success without a start no longer crashes the widget |
| B15 | medium | Minimum notice re-checked at submit: a 6-minute form fill earned a 409. | fixed: 10-minute grace on the re-check only |
| B16 | low | Horizon stepped by 24 h and skipped a day across the spring-forward night. | fixed: one step per local calendar day |
| B17 | low | Max-per-day counted mailed confirmations, so a cancelled booking consumed the cap for 60 days. | open |
| B18 | low | Display names unquoted in To; "Smith, John" became two recipients. | fixed |
| B19 | low | Click tracker awaited PostHog with no timeout. | fixed: 1.5 s |
| B20 | low | IP time zone echoed unescaped; `esc()` missed the apostrophe. | fixed |
| B21 | low | Month navigation limit judged on the device clock, not the chosen zone. | fixed |
| B22 | low | Slot and submit read link settings separately; a Mail HQ blip between them re-validated against defaults. | open |

Open after this pass: B17, B22. Weekly follow-up: the `cto-weekly` robot in hayat-cloud-ops reads this file first.

## cto-weekly, first run (dry), 28 Oct 2026 12:31 UTC

Robot findings on this repo, fixed the same day: an Instagram token sat as a literal fallback in `.github/workflows/instagram-post.yml` of this PUBLIC repo since 24 June (moved to the `INSTAGRAM_TOKEN` secret; Hayat must revoke it in Meta and issue a fresh one); the reminders cron now fails closed with a timing-safe compare; the reminder claim carries the event's etag (`If-Match`), so two overlapping runs cannot both send.

Still open from that run: `/api/book` has no rate limit (honeypot and slot check only); the daily cap stops counting a meeting once it has started; switching off the default `call` link does not block slugs with no row of their own (they fall back to it by design, see B5).

## cto-weekly, 2 Nov 2026

Live at the start: `/api/slots?s=call` 588 slots in Asia/Dubai, `/call` 200 with `book.js?v=7`, deploys green. DST maths re-run by hand (London 25 Oct, New York 1 Nov, Dubai none): correct. The new `w=` window parameter is display-only; `book()` re-checks the full diary.

Fixed in 3ce015d3 (deployed 2 Nov 2026, slots and page re-checked live):

| Severity | Where | Finding |
|---|---|---|
| medium | `lib/booking.js:530` | a Gmail error on the confirmation after the event existed answered the guest 500 and skipped `scheduleReminders`; Clara's reminders then read "Re: undefined" / "Hi undefined" in London time. Insert now carries first/tz/subj; the failure is logged when the event exists |
| medium | `lib/booking.js:446` | `lostRace` counted events Hayat declined (freeBusy does not): every booking of that slot was deleted with a 409 |
| low-medium | `lib/booking.js:412` | since B6's live recompute, r1/r2 skipped at booking (booked after 6pm the night before, or inside the hour) fired minutes after the confirmation |
| low | `lib/booking.js:269` | a backslash in the guest name left the quoted To display name unterminated |

Still open: `/api/book` rate limit; B17 (cap counted from mailed confirmations, `lib/booking.js:221`); B22 (slots and submit read settings separately); the daily cap stops counting a meeting once it has ended (`lib/booking.js:180`) and switches off entirely when the Gmail search fails (`:190`); `lostRace` ignores the 15-minute buffers, so two racing guests can land back to back; a required question over 120 characters, with stray whitespace, or after the 10th can never be answered (`api/book.js:24`, latent: the `call` link has none); a bare CR in notes reaches the .ics fallback (`icsEsc`); December's month step in `assets/book.js:78` builds January of the same year (Next always enabled).

## cto-weekly, 9 Nov 2026

Live at the start: `/api/slots?s=call` 512 slots in Asia/Dubai (first 12 Nov 05:00 UTC), `/call` 200 with `book.js?v=7`, deploys green. No engine changes since 3ce015d3.

Fixed (pushed to main 9 Nov 2026, checked with `node --check` and `node -e`):

| Severity | Where | Finding | Commit |
|---|---|---|---|
| medium | `lib/booking.js:251` | `icsEsc` escaped only `\n`: a bare CR from the notes box ended the line in the fallback .ics, so a guest could add properties to the invite on Hayat's calendar. All line breaks escaped | 059ef548 |
| low-medium | `lib/booking.js:445` | `lostRace` ignored the link's buffers: two racing guests could land back to back. Widened by the link's buffers in `book()`; the healer keeps 0 | 059ef548 |
| low | `api/book.js:23` | answers cut at 10 while Mail HQ allows any number of questions; a required 11th could never be answered. Cap 30 (labels are already trimmed and capped at 120 by Mail HQ, so that part of the 2 Nov item is not reachable) | 059ef548 |
| low | `assets/book.js:78` | December's Next built "2026-01-01" and was always enabled. Real Date step; `book.js?v=8` | 14446d9e |

Still open: `/api/book` rate limit (needs a store; none in this repo); B17 (cap counted from mailed confirmations, `lib/booking.js:221`); B22 (slots and submit read settings separately); the daily cap stops counting a meeting once it has ended and switches off when the Gmail search fails.

## cto-weekly, 24 Nov 2026

Live at the start: `/api/slots?s=call` 587 slots in Asia/Dubai (first 24 Nov 10:30 UTC, last 24 Dec 18:30 UTC = 22:30 Dubai, matching the link's 09:00-23:00 hours), `/call` 200 with `book.js?v=8`, deploys green, Mail HQ settings URL answers 200. One engine change since 9 Nov (272b1197, call brief started after a booking: awaited with a 4 s timeout, its failure only logged). Nothing broken found; no code change this week.

Note for Hayat (not a code fault): Mail HQ moved its home zone to Cape Town on 19 Nov, but both links have no zone of their own, so the engine uses his Google Calendar's zone, which is still Asia/Dubai. The page therefore offers 09:00-23:00 Dubai, which is 07:00-21:00 in Cape Town. Changing the calendar's zone in Google, or setting a zone on the link in Mail HQ, moves it; this pass changes no settings.

Still open: `/api/book` rate limit (needs a store); B17 (cap counted from mailed confirmations, `lib/booking.js:221`, latent while both links have no daily cap); B22 (slots and submit read settings separately, `lib/booking.js:459`: on a cold instance with Mail HQ unreachable the submit checks against built-in 09:00-18:00 and can refuse an evening slot as taken); the daily cap stops counting a meeting once it has ended and switches off when the Gmail search fails (latent, no cap set).

## cto-weekly, 30 Nov 2026

Live at the start: `/api/slots?s=call` 576 slots in Asia/Dubai (first 30 Nov 07:30 UTC, last 30 Dec 18:30 UTC = 22:30 Dubai, matching the link's 09:00-23:00 hours), `/call` 200 with `book.js?v=8`, deploys green. No change to `lib/`, `api/`, `assets/book.js` or `call/` since 24 Nov, so no code change this week.

Still open (unchanged): `/api/book` rate limit (needs a store); B17 (cap counted from mailed confirmations, `lib/booking.js:221`, latent while both links have no daily cap); B22 (slots and submit read settings separately, `lib/booking.js:459`); the daily cap stops counting a meeting once it has ended and switches off when the Gmail search fails (latent, no cap set); the zone note from 24 Nov (links follow the Google Calendar zone, still Asia/Dubai, while Mail HQ's home zone is Cape Town).

## cto-weekly, 7 Dec 2026

Live at the start: `/api/slots?s=call` 539 slots in Asia/Dubai (first 7 Dec 07:30 UTC, last 6 Jan 18:30 UTC = 22:30 Dubai), `/call` 200 with `book.js?v=8`, deploys green. No engine change since 30 Nov; this pass re-read `api/book.js` and `lib/booking.js`.

Fixed (pushed to main 7 Dec 2026, checked with `node --check` and the handler run against a stubbed `book()`):

| Severity | Where | Finding | Commit |
|---|---|---|---|
| medium | `api/book.js:24` | regression from this audit's own 9 Nov fix (059ef548): the answers loop's body sat inside a `//` comment, so no answer was stored (a required question would refuse every booking, optional answers never reached the event) and the name check became the loop body, skipped whenever there are no answers, which is every booking on both live links. Before: name "" answered 200; after: 400, and answers arrive | 5092b927 |

Still open (unchanged): `/api/book` rate limit (needs a store); B17 (cap counted from mailed confirmations, `lib/booking.js:221`, latent while both links have no daily cap); B22 (slots and submit read settings separately, `lib/booking.js:459`); the daily cap stops counting a meeting once it has ended and switches off when the Gmail search fails (latent, no cap set); the zone note from 24 Nov (links follow the Google Calendar zone, still Asia/Dubai, while Mail HQ's home zone is Cape Town).

## cto-weekly, 14 Dec 2026

Live at the start: `/api/slots?s=call` 539 slots in Asia/Dubai (first 14 Dec 07:30 UTC = 11:30 Dubai, the first step after the 4-hour notice from 03:21 UTC; last 13 Jan 18:30 UTC = 22:30 Dubai, matching the link's 09:00-23:00 hours), `/call` 200 with `book.js?v=8`, deploys green, Mail HQ settings URL answers 200 in 0.3 s. No change to `lib/`, `api/`, `assets/book.js` or `call/` since 7 Dec, so no code change this week.

Still open (unchanged): `/api/book` rate limit (needs a store); B17 (cap counted from mailed confirmations, `lib/booking.js:165`, latent while both links have no daily cap); B22 (slots and submit read settings separately, `lib/booking.js:459`); the daily cap stops counting a meeting once it has ended and switches off when the Gmail search fails (latent, no cap set); the zone note from 24 Nov (links follow the Google Calendar zone, still Asia/Dubai, while Mail HQ's home zone is Cape Town).

## cto-weekly, 21 Dec 2026

Live at the start: `/api/slots?s=call` 576 slots in Europe/London (first 21 Dec 09:00 UTC = 09:00 London, last 20 Jan 22:30 UTC = 22:30 London), `/call` 200 with `book.js?v=8`, deploys green. No change to `lib/`, `api/`, `assets/book.js` or `call/` since 7 Dec, so no code change this week.

Closed: the zone note from 24 Nov. Mail HQ 50ef7d6 (17 Dec) fills a link's empty time zone from where Hayat's device says he is, so `/call` now runs on London time instead of the Google Calendar setting (still Dubai). The link's 09:00-23:00 hours now read as London wall clock, which is why slots run to 22:30 London; that is the link's own setting, not changed here.

Still open: `/api/book` rate limit (needs a store); B17 (cap counted from mailed confirmations, `lib/booking.js:165`, latent while both links have no daily cap); B22 (slots and submit read settings separately, `lib/booking.js:459`); the daily cap stops counting a meeting once it has ended and switches off when the Gmail search fails (latent, no cap set); new, low: if Mail HQ cannot be reached on a cold instance, `BASE_LINK` has no zone and `slots()` falls back to `calendarTz()` (`lib/booking.js:212`), which is the Google setting still on Dubai, so 9-18 would be offered in Dubai hours until Mail HQ answers again. Not changed: the right fallback zone is Hayat's call (update the Google Calendar setting, or pin `BASE_LINK.tz`).

## cto-weekly, 28 Dec 2026

Live at the start: `/api/slots?s=call` 558 slots in Europe/London (first 28 Dec 09:00 UTC, last 27 Jan 22:30 UTC, matching the link's 09:00-23:00 hours), `/call` 200 with `book.js?v=8`, deploys green. No engine change since 7 Dec; this pass re-read `lib/booking.js` and `api/`.

Fixed (pushed to main 28 Dec 2026 in 1de28496, `node --check`, run by hand against a stubbed Google; slots and page re-checked live after the deploy):

| Severity | Where | Finding |
|---|---|---|
| medium | `lib/booking.js:434` (sendDueReminders) | one event Google refused to mark threw out of the loop, so every later meeting in that run got no reminder from Clara, again on each tick while it failed. Stubbed run: before, threw with 0 sent; after, the failure is logged and the next meeting's reminder goes |
| low | `lib/booking.js:271` (addr) | a guest name outside ASCII (José, 李) went raw into the To header of the confirmation and the reminders, which is not valid mail. Now RFC 2047 encoded words, each under 75 characters; plain names unchanged |

Still open: `/api/book` rate limit (needs a store); B17 (cap counted from mailed confirmations, `lib/booking.js:165`, latent while both links have no daily cap); B22 (slots and submit read settings separately); the daily cap stops counting a meeting once it has ended and switches off when the Gmail search fails (latent, no cap set); with Mail HQ unreachable on a cold instance the page falls back to the Google Calendar zone (`lib/booking.js:212`; the setting was Dubai when last read); new, low: `npm audit` lists 14 advisories (11 high, mostly undici) in packages only `scripts/` can use; the booking engine and `api/` load nothing but Node's own `crypto`.
