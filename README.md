# Election Volunteers (מלווי הבחירות)

A non-partisan civic platform that matched elderly people, Holocaust survivors, people with disabilities and care facilities with nearby volunteers, who drove or accompanied them to vote in Israel's October 2026 election.

**Live site:** [election-volunteers.org](https://www.election-volunteers.org)

**In the press (Hebrew):**
- [Kan 11: interview with Esti Peretz](https://kan.org.il/content/kan/kan-b/p-10023/607_2249_20260809) (from minute 52)
- [Reshet 13: interview on *Potchim Yom*](https://drive.google.com/file/d/1yEncBGs_zSm3r4T-Ij1XgpVmg1c8AO-L/view?usp=drive_link)
- [Ynet: article](https://www.ynet.co.il/news/elections2026/article/yokra14911905)
- [Maariv: article](https://www.maariv.co.il/news/politics/article-1352714)
- [104.5FM (Maariv radio)](https://1045fm.maariv.co.il/programs/media.aspx?ZrqvnVq=JFFGIF&c41t4nzVQ=FEG)
- [Shavvim: article](https://shavvim.co.il/2026/09/14/%D7%9E%D7%AA%D7%A7%D7%A9%D7%99%D7%9D-%D7%9C%D7%94%D7%92%D7%99%D7%A2-%D7%9C%D7%A7%D7%9C%D7%A4%D7%99-5000-%D7%9E%D7%AA%D7%A0%D7%93%D7%91%D7%99%D7%9D-%D7%9E%D7%97%D7%9B%D7%99%D7%9D-%D7%9C%D7%94%D7%A1/)

## Impact

| 7,376 | 514 | 1,841 | ~1,500 |
|:---:|:---:|:---:|:---:|
| volunteers | localities | people reached the polls | concurrent users on election day |

## Screenshots

The user-flow screens use local test data. The production screens show aggregate numbers only.

| | |
|:---:|:---:|
| <img src="docs/screenshots/landing.png" width="420" alt="Landing page"><br>**Landing page:** sign-up for volunteers, voters and care facilities, in 5 languages | <img src="docs/screenshots/volunteer-new-match.png" width="420" alt="New match, volunteer view"><br>**New match:** the volunteer calls the voter, then approves or declines |
| <img src="docs/screenshots/volunteer-approved.png" width="420" alt="Approved matches"><br>**Approved rides:** one to a private voter, one to a care facility | <img src="docs/screenshots/voter-view.png" width="420" alt="Voter view"><br>**Voter view:** the assigned volunteer's contact details |
| <img src="docs/screenshots/facility-view.png" width="420" alt="Care facility view"><br>**Care facility view:** every volunteer assigned to its residents | <img src="docs/screenshots/admin-stats.png" width="420" alt="Admin dashboard"><br>**Admin dashboard:** live stats on volunteers, voters, facilities and matches |
| <img src="docs/screenshots/election-day.png" width="420" alt="Election-day tracker"><br>**Election-day tracker:** expected vs. completed rides, hour by hour | <img src="docs/screenshots/final-results.png" width="420" alt="Final results"><br>**After the election:** final results |

## Architecture

```mermaid
flowchart LR
    U["Browser<br/>volunteers · voters · facilities · admins"] --> W

    subgraph Vercel
        W["Expo web app<br/>React 19 · React Native Web<br/>static output"]
    end

    subgraph Supabase
        A["Auth"]
        DB[("PostgreSQL + PostGIS<br/>Row Level Security")]
        EF["Edge Functions (Deno)<br/>matching · notifications · phone OTP"]
        CR["pg_cron<br/>reminders · stats refresh"]
    end

    W --> A
    W -->|"RPC / REST"| DB
    W --> EF
    CR --> DB
    CR --> EF
    DB -->|"triggers"| EF
    EF --> TW["Twilio<br/>WhatsApp"]
    EF --> RS["Resend<br/>email"]
    W --> GP["Google Places<br/>address autocomplete"]
    GH["GitHub Actions"] -->|"deploy"| W
```

## How matching works

There are two kinds of people asking for help, and each gets its own matching flow.

### Private voters: offer and claim

1. **Find candidates.** One PostGIS query returns up to 200 volunteers within 10 km of the voter, nearest first. It applies the hard rules in SQL:
   - same city, or a volunteer willing to help in neighboring towns
   - matching gender, unless either side chose "doesn't matter"
   - a car if the voter needs a ride, and a wheelchair-accessible car if they need one
   - nobody who already declined this voter
2. **Filter.** The candidates then go through the soft rules: overlapping time windows (morning, noon, evening), a shared language, and a 2 km walking radius when neither side has a car.
3. **Offer.** The voter is offered to the top 5 matching volunteers at once, and each offer lasts 2 hours. Volunteers get a WhatsApp message and email, and see a teaser on their dashboard with no name, phone number or address.
4. **Claim.** The first volunteer to tap "show details" gets the match. The claim is a single database function that locks the relevant rows (`SELECT … FOR UPDATE`), so two volunteers can't claim the same voter. The voter's other offers are marked as lost, and those volunteers see a note that someone else got there first.
5. **Confirm.** The volunteer calls the voter, agrees on a time, then approves or declines in the app. A decline returns the voter to the pool, and the next run offers them to everyone except the volunteer who declined. Expired offers go back into the pool the same way.

Every run also produces a decision log: which candidate was skipped and why (too far, no shared time slot, no shared language, nobody available). That made it easy to explain why a specific voter was still waiting.

### Care facilities: capacity-based assignment

Each facility states how many volunteers it needs, and how many of those need an accessible vehicle. A second matching function fills the slots with volunteers from the same or a neighboring town whose time windows overlap. Volunteers are assigned directly, with no offer stage, because the facility coordinates its own residents.

## WhatsApp completion reminders

On election day the system had to know which rides actually happened, without asking thousands of volunteers to open the site.

- **Reminder.** A pg_cron job runs during voting hours. When a ride's agreed time window ends and the ride still isn't marked completed, the volunteer gets a WhatsApp message with three quick-reply buttons: *Done*, *Not yet*, *There's a problem*. Each ride gets one reminder, so the job is safe to rerun.
- **Reply → data.** A webhook receives the button reply, verifies Twilio's request signature, and finds the ride by the ID of the message being replied to. It then updates the database:
  - **Done** marks the ride as completed, which shows up on the live election-day dashboard right away.
  - **Not yet** clears the reminder and schedules another one 2 hours later.
  - **There's a problem** records the response and emails the team the details of the volunteer, the voter and the ride, so someone can follow up.
- **Confirmation.** The volunteer gets a WhatsApp reply confirming what was recorded. Any other message sent to the number gets an auto-reply pointing to the contact email.

## More engineering highlights

- **Privacy by design.** Row Level Security is on for every table. A voter's name, phone number and address are revealed only after a volunteer claims the match. Accounts are soft-deleted, and sign-up is protected by hCaptcha.
- **Event-driven notifications.** Database triggers send WhatsApp messages (Twilio) and emails (Resend) whenever an offer or an assignment is created. Phone numbers are verified by OTP.
- **Admin control panel.** Live stats are served from a materialized view that pg_cron refreshes concurrently. The panel also covers care-facility approvals, manual assignment, and an election-day screen that tracks expected vs. completed rides hour by hour.
- **Five languages** (Hebrew, English, Russian, Arabic, Amharic) with full right-to-left support.

## Tech stack

- **Frontend:** React 19, Expo (React Native Web, static web output), TypeScript, React Query, react-hook-form + Zod
- **Backend:** Supabase: PostgreSQL 17 + PostGIS, Auth, Deno Edge Functions, pg_cron
- **Integrations:** Google Places API, Twilio WhatsApp, Resend, hCaptcha
- **Infrastructure:** Vercel, Supabase, GitHub Actions

---

Source code is private. Available for review on request.
Copyright (c) 2026 Stav Hayoun Noiberg. All rights reserved.
