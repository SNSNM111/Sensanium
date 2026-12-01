# App interface for the €1B path

Last updated: 1 December 2026. Status: **built** (preview release r42), except the items under [Not built yet](#not-built-yet).

The pitch deck now shows a [Path to €1B](https://github.com/SNSNM111/Sensanium/blob/main/docs/financial-plan.md#path-to-1b-upside-scenario) next to the careful base case. It uses three levers from Year 3: bookings become the main business, Sensanium opens in more EU countries, and employers and insurers pay for their staff. This page lists the interface changes that make those levers possible, screen by screen, so they can be built in the app.

## Ground rules that don't change

- No health claims. Bookings are lifestyle suggestions, never treatment.
- At most **one booking suggestion a day** on Today, and only when **Use my health patterns for trips and treatments** is on.
- Doctor's guidance, "easier day" rules (no heat or cold) and allergies still filter every booking.
- What is suggested comes only from the person's data and its published rule ([how suggestions are chosen](intelligence.md)). The 15% commission never changes which trip or treatment is shown, or its order.
- Booking requests contain only what the person enters, never health data.
- Journey data is never used for bookings unless its own switch is on, and is never shared with an employer or insurer.
- Addiction support stays free of any paywall.
- An employer or insurer **never sees a member's data**, only how many people use Sensanium.

## 1. Bookings become the business

| Screen | Change |
| --- | --- |
| Bottom bar | New order: **Today · Trips · Treatments** · Mind · Health · Fitness · Journey, so bookings sit next to Today. |
| Today | New **Something good this week** card after the plan: one matched treatment (venue, example price, **Request a booking**, the 15% note) or one matched trip (**Plan it with the concierge**). Hidden when nothing matches. |
| New **Your bookings** screen | One list of stay inquiries, treatment requests and session requests with status (Sent · Confirmed · Done) and **Book again**. Opens from Profile and from the top of Trips and Treatments. Replaces the two separate lists in Profile. |
| After a booking | A private **How was it?** (1–5) the day after, used only to improve which partners are shown. |
| Wellness fund | When the goal is reached, the existing **Plan it with the concierge** also offers **Book a treatment** for smaller goals (massage, spa day). |

## 2. More EU countries

| Screen | Change |
| --- | --- |
| Onboarding, step 2 | New **Where do you live?**: country, then city. Live now: Netherlands and Germany (Berlin). Anywhere else: "We're not in your country yet. We'll let you know when we open" (optional email), and the app still works without bookings. |
| Profile › **Country and language** | Change country and city; app language: English, Deutsch, Nederlands first. Prices stay in euros. |
| Treatments and Trips | Partners filtered by the person's country and city; **Coming soon in your city** when there are none yet. |
| Professionals | Filter by country of registration (cross-border rules in [doctors](doctors.md) and [psychologists](psychologists.md)). |
| Legal | The legal notice and terms pick the person's country version once more countries open. |

## 3. Employers and insurers (Sensanium for Work)

| Screen | Change |
| --- | --- |
| Welcome and sign-up | Link **Have a code from your employer or insurer?** opens a code field. A valid code shows "Covered by <Company>" and skips payment. |
| Profile › **Membership** (new card) | Either "€10 a month" or "Covered by <Company> until <date>", plus **What your employer sees**: only how many people use Sensanium, never your data. |
| Treatments and Trips | Perks the employer pays for show as "Included by <Company>" on the card. No perks, no label. |
| Not in this app | The employer and insurer dashboard (seats, usage counts, invoices) is a separate web admin, built later. |

## Data

- The profile gets a country, a city, a language and an optional membership from an employer or insurer (company, code, end date).
- The server stores those fields, plus a list of sponsor codes (code, company, seats, end date) and one view over everything a person has booked.
- Partner venues get a country and a city, and are filtered by them.
- Tests for: tab order, one booking card at most, guidance and easier-day filters on the booking card, code validation, and that a sponsored profile never sends data to the sponsor.

## Legal and small print

- The employer and insurer code changes who pays and adds a new party: update the [Terms of use](legal/terms.md) and [Privacy notice](legal/privacy.md) and ask people to accept the new version.
- Add a section on Sensanium for Work to the Disclaimers and safety page; screens keep only the short line "Your employer never sees your data".

## Order of work

1. Country, city and language (needed before any second country opens).
2. Bookings: tab order, Today card, Your bookings, How was it?
3. Employer and insurer code and the Membership card.

## What's built

- **Bottom bar:** Today · Trips · Treatments · Mind · Health · Fitness · Journey.
- **Onboarding, step 2 of 5: Where do you live?** Netherlands or Germany as chips, "Another country" for the other 25 EU countries and "Outside the EU". A city for live countries (Amsterdam, Utrecht, Rotterdam, The Hague, Haarlem, Arnhem, Nijmegen; Berlin), or "We're not in your country yet" with an optional email for one message when bookings open. It can be skipped, and nothing is hidden until the person says where they live. Only country and city, never an address.
- **Profile › Country and language:** the same form, plus the app language. English works now; Deutsch and Nederlands show "being translated". Prices stay in euros.
- **Treatments and Trips:** partner venues near the person first (their city, then the rest of their country, each in a fixed order), with six sample venues in Berlin. Where bookings aren't open, the venue list says "Coming soon in <country>" and the concierge button on trips is replaced by the same line. A **Your bookings** link sits at the top of both tabs.
- **Professionals:** a "Registered in" filter (All countries, the Netherlands, Germany) that starts at the person's country, and each card says where the professional is registered.
- **Today › Something good this week:** after the plan, at most one booking idea: the first matched treatment that the person's doctor's guidance allows, at a venue near them, with the example price, **Request a booking** and the 15% line; otherwise the first matched trip with **Plan it with the concierge**. Only when **Use my health patterns for trips and treatments** is on; nothing where bookings aren't open; easier-day rules already leave heat and cold out. Its Sensanium Insight shows the data and the rule.
- **Your bookings:** one list of treatment requests, stay inquiries and session requests, newest first, with Sent · Confirmed · Done, **Book again** and remove. It replaces the two lists in Profile.
- **How was it?:** from the day after a treatment, a private 1–5 rating on the booking, also as a line on Today. Ratings are never published; they're used only to improve which partners are shown.
- **Wellness fund:** when a massage or spa day goal is reached, **Book a treatment** sits under **Plan it with the concierge** (not for treatments the person's guidance leaves out, and only where bookings are open).
- **Sensanium for Work:** "Have a code from your employer or insurer?" on the welcome and sign-up screens and in Profile › **Membership** ("€10 a month after launch" or "Covered by <Company> until <date>", **What your employer sees**, **Stop using this code**). Treatments the sponsor pays for show "Included by <Company>"; perks never change what's suggested or the order. The preview accepts two fictional sample codes, SAMPLE-WORK and SAMPLE-CARE.
- **Server:** a migration adds country, city, language, the waitlist email and the membership to profiles; a `sponsors` table nobody signed in can read; `redeem_sponsor_code`, the only way a membership gets on a profile (valid code, end date, free seat, 10 wrong tries a day at most); `sponsor_usage`, counts per code that stay empty below 10 people; a private rating on treatment bookings with `rate_treatment_booking` (owner only, from the day after); and a `my_bookings` view over the three request tables.
- **Legal:** Terms of use and Privacy notice revision 3 (location, waitlist email, Sensanium for Work, private ratings, ranking by place), and a Sensanium for Work section on the Disclaimers and safety page.
- **Tests:** tab order, one booking card at most, guidance and easier-day filters on the card, commission and perks never changing the order, venues by country and city, the place form and waitlist, languages, ratings, codes (sample, invalid, ended), and that a sponsored profile sends nothing to the sponsor; on the database, closed code lists, seats, end dates, tries, counts only from 10 people, and ratings.

## Not built yet

- **German and Dutch translations.** The language setting is there; the text is still English.
- **The employer and insurer dashboard** (seats, usage counts, invoices): a separate web admin, later. The `sponsor_usage` view is ready for it.
- **Country versions of the legal documents**, once a second country's company details and lawyer review exist.
- **Real partners in Berlin and real employers.** Venues, professionals and codes are labelled samples.
- **Trips by country.** Trip destinations already have a country; the concierge opens country by country with bookings. Destinations themselves aren't filtered by where the person lives, because trips are meant to go somewhere else.

