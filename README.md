<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg">
  <img alt="Nugzari Rostiashvili — Full-stack .NET + Angular developer. Booking systems, admin dashboards and internal tools — built fast, tested, handed over cleanly." src="assets/banner-light.svg" width="100%">
</picture>
</p>

**I build the software a business runs on every day: schedules, bookings, back-office dashboards and admin tools.**<br>
4+ years of full-stack .NET + Angular work on banking and national customs systems, now available for freelance projects.

**[Live demos](#projects)** · **[Work with me](#work-with-me)** · Tbilisi, Georgia (UTC+4)

## What I build

- **Booking and scheduling systems** — calendars, availability rules, reminders, no double-booking.
- **Admin dashboards** — data grids, filters, stats and the everyday actions your team clicks all day.
- **Internal tools** — replace the spreadsheet or the slow legacy screen with something fast and tested.
- **AI features in business apps** — document extraction, with the checks and human review that make it safe to rely on.

## Projects

### 1. AI invoice intake (Tallyline)

<p>
<a href="https://nugo128.github.io/invoice-intake-ai/">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/tallyline-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="assets/tallyline-light.png">
    <img alt="Invoice review screen: the PDF on the left with the source of each value highlighted, extracted fields with confidence scores on the right, and a caught error where the line items don't add up to the subtotal" src="assets/tallyline-light.png" width="100%">
  </picture>
</a>
</p>

**AI invoice and receipt intake** — drop in a PDF or a photo; Claude extracts the vendor, dates, line items and totals, each with a confidence score. Fifteen rules check the maths, tax, dates and duplicates, and a reviewer approves before anything counts. Click a field to see where it was read on the page.<br>
ASP.NET Core (.NET 10), EF Core, Angular 22, background processing, an audit trail and CSV/JSON export. The live demo replays recorded extractions of the sample documents; run it locally with your own API key to read your files.

**[Live demo →](https://nugo128.github.io/invoice-intake-ai/)** · [Code](https://github.com/nugo128/invoice-intake-ai)

### 2. Clinic booking dashboard

<p>
<a href="https://nugo128.github.io/clinic-booking-demo/">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/clinic-booking-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="assets/clinic-booking-light.png">
    <img alt="Clinic booking dashboard: day schedule for four doctors on desktop, and the same day on a phone" src="assets/clinic-booking-light.png" width="100%">
  </picture>
</a>
</p>

**Clinic booking dashboard** — a front-desk app for a small clinic: day schedule per doctor, bookings with overlap and working-hours rules, client records, an SMS reminder queue and weekly stats.<br>
Undo, keyboard shortcuts, light/dark themes and a real phone layout, covered by unit and end-to-end tests.

**[Live demo →](https://nugo128.github.io/clinic-booking-demo/)** · [Code](https://github.com/nugo128/clinic-booking-demo)

### 3. Clinic booking — full-stack

<p>
<a href="https://nugo128.github.io/clinic-booking-fullstack/">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/fullstack-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="assets/fullstack-light.png">
    <img alt="Full-stack clinic booking app: day schedule with a signed-in front-desk user, and the phone layout" src="assets/fullstack-light.png" width="100%">
  </picture>
</a>
</p>

**The same product with a real back end** — ASP.NET Core (.NET 10) Minimal API and Angular 22 (signals, zoneless): sign-in with front-desk / doctor / admin roles, PostgreSQL with a database-level guard against double booking, a background reminder job, an audit log, Docker and CI.<br>
The live demo runs the Angular app in the browser with an in-memory back end; the API runs locally with one command.

**[Live demo →](https://nugo128.github.io/clinic-booking-fullstack/)** · [Code](https://github.com/nugo128/clinic-booking-fullstack)

### 4. Legacy upgrade case study

<p>
<a href="https://nugo128.github.io/clinicdesk-modernization/">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/modernization-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="assets/modernization-light.png">
    <img alt="Before and after: the AngularJS sample legacy app next to the upgraded Angular 22 app" src="assets/modernization-light.png" width="100%">
  </picture>
</a>
</p>

**AngularJS + .NET Framework → Angular 22 + .NET 10, step by step** — a sample legacy app built for this case study, upgraded with characterization tests written first, a side-by-side switchover, and before/after numbers measured from the repo.<br>
Every step is its own commit, so the migration can be read like a story.

**[Before / after demo →](https://nugo128.github.io/clinicdesk-modernization/)** · [Code](https://github.com/nugo128/clinicdesk-modernization)

## Experience

- **Commercial bank** (current) — full-stack .NET + Angular: a rule engine that applies regulatory changes to every customer in bulk, a business-critical liens platform and tariff-management dashboards.
- **National customs systems** (before) — dashboards, data grids and e-services, plus a Vue 2 → Vue 3 migration.
- **MSc Information Systems (DevOps)** — in progress.

**Tech:** C# · ASP.NET Core · Entity Framework Core · REST APIs · Angular · TypeScript · Vue · SQL · Oracle · Git · AWS

## How I work

1. **Fixed scope and price** agreed before I start.
2. **A working build early**, so you can click through it, not just read updates.
3. **Tests on the parts that matter**; I use AI tools and review everything I ship.
4. **Clean handover** — code, setup notes and a short walkthrough video.

## Work with me

Have a booking flow, dashboard or internal tool in mind? Send me a short description and I'll reply with a plan and a fixed quote.

- **GitHub:** [@nugo128](https://github.com/nugo128) — browse the code before we talk
