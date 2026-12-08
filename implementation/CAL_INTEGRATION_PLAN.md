# Cal.com booking on the Meridian demo site

> Issue #1. From the course lessons "Calendly Installation" and "CAL Overview", done with Cal.com.

## Goal
A visitor clicks any "Book a call" button, answers a few short questions, picks a time, and the
meeting lands in the owner's Google Calendar. No backend, no login, no admin section on the site:
Cal.com does that part.

## Why Cal.com and not Calendly
Free plan: unlimited event types, confirmation and reminder emails, webhooks (for n8n later).
Free Calendly allows one event type and keeps reminders for paid plans.

## Approach: embed, not API
- Cal.com's JavaScript embed, shown **inline inside our own popup**. No API key, nothing secret on the site.
- The embed script is loaded **only when the visitor reaches the calendar step**. The page stays fast, and no third party is contacted before the visitor asks for it.
- The site is one static `index.html` (GitHub Pages), so the settings live in one small block at the top of the booking script, not in a `.env` file. The link is public anyway.

## The flow
1. Click "Book a call" (header, hero, Engagements, final section, footer).
2. **Popup, step 1: a short form.** Name, email, what to focus on, when to start, optional note.
3. **Popup, step 2: the calendar.** Name, email and the answers are already filled in.
4. Cal.com sends the confirmation email and writes the meeting to Google Calendar.

Why the form first: the owner knows what the person wants and how soon before the call happens.

## Settings (one block in `index.html`)
| Setting | What it is |
|---|---|
| `CAL_LINK` | The event link without the domain, for example `your-name/30min`. Empty = setup message instead of the calendar |
| `BRAND` | The gold used for buttons inside the calendar (no `#` needed by Cal.com is handled in code) |

## What has to match in Cal.com
The two dropdowns are passed to Cal.com by **identifier**. In the event type, under "Booking questions", add:
| Question | Identifier | Type | Options (exact spelling) |
|---|---|---|---|
| What would you like to focus on? | `focus` | Select | Retirement planning / Investment review / Tax strategy / Estate and legacy |
| When are you looking to start? | `timeline` | Select | Immediately / In 3-6 months / Just exploring |

If an option is spelled differently in Cal.com, that answer arrives empty. This was the bug in the lesson.

## Tasks
- [x] Popup in the site's own style (navy, gold, Fraunces), two steps, progress dots
- [x] Booking buttons open the popup; the two dead buttons in the final section now work (book, and call by phone)
- [x] Form checks name and email before moving on
- [x] Calendar loaded on demand, dark theme, gold accent, name/email/answers passed in
- [x] Fallback 1: no link set yet: a clear setup message, never a broken box
- [x] Fallback 2: calendar did not load in 8 seconds: a button that opens the booking page in a new tab
- [x] Keyboard: Esc closes, focus stays inside the popup, focus returns to the button
- [x] Phone layout

## Checklist before going live
- [x] Dimitris: create the Cal.com account (username `gautomations`)
- [x] Add the two booking questions above to the event type
- [x] Put the link in `CAL_LINK` (`gautomations/30min`)
- [x] Book one test meeting: answers arrive filled in (Dec 8 test, booked for Dec 9 9:00 am)
- [x] In Cal.com: workflow "Reminder 1 hour before" on all links (confirmation email is sent by Cal.com by default)
- [ ] Merge (this publishes to the live GitHub Pages site)

## Later
- Webhook from Cal.com to n8n on every booking (text message, CRM, sheet)
- A second event type (for example a 15-minute intro) with a choice in step 1
