# Health data and EU rules

Sensanium is a **wellbeing app, not a medical device**. It can use a wide range of everyday health data, as long as three things stay true:

1. **It stays out of medical purposes.** Under the EU Medical Device Regulation (MDR) it's the intended purpose that decides: software that diagnoses, monitors a disease, predicts illness or guides treatment is a medical device. Lifestyle and wellbeing software without medical claims is not ([MDCG 2019-11](https://ec.europa.eu/docsroom/documents/37581/attachments/1/translations/en/renditions/native)).
2. **Every health signal is treated as special-category data** under GDPR Article 9, used only with explicit, separate, opt-in consent that can be withdrawn at any time.
3. **Only what a suggestion needs is kept**: daily summaries, not raw second-by-second streams.

This page is a product view of the rules, not legal advice. A privacy lawyer and data protection officer should review it before launch.

## Which data Sensanium uses

### Used, with its own switch (in the app today)

| Data type (switch) | What it includes | What Sensanium does with it |
|---|---|---|
| **Sleep** | Sleep duration, bedtime | Today's plan, wind-down and food timing, restful trips and treatments (when switched on) |
| **Heart** | HRV, resting heart rate | Whether today suits effort or an easier day |
| **Activity** | Steps, active minutes | How much effort to suggest; a jump of 40% in training load keeps a day moderate |
| **Overnight signals** | Breathing rate and skin temperature while asleep, compared only with the person's own usual | An easier day when readings differ clearly from usual. Sensanium can't tell why and never names a cause. |
| **Daylight** | Minutes outdoors in daylight | A daylight walk when the person has had much less than usual |

**Where readings come from.** Readings can come from **Apple Health** in the iPhone app, from a wearable through Thryve (in testing), or from what the person types in. Apple Health works like this:

- The person ticks the data types first (nothing is ticked for them), then iOS shows Apple's own screen to choose each type. Ticking a type also switches it on in Data & consent.
- Sensanium reads the last five weeks on the phone each time the app opens and keeps them in memory only. Nothing from Apple Health is copied to Sensanium's server or saved on the phone by Sensanium; only the choice to connect is saved (`profiles.apple_health`). "Copy my data" says this rather than listing values Sensanium doesn't hold.
- Where two apps or devices wrote the same thing for a day (an Apple Watch and a ring, say), the one with the most data is used, so nothing is counted twice. Steps come from Apple Health's own daily totals, which already count iPhone and Watch steps once. Sleep starting between 12:00 and 18:00 is a nap and doesn't count as a night.
- **Questionnaire results** (anxiety risk from GAD-7, depression risk from PHQ-9, answered in the Health app on iOS 18 and later) have their own tick, off by default and separate from the reading types. They are shown on Mind only: the newest of each, in Apple's own words ("Moderate", "Mild"), with the date and "as Apple Health recorded them". Sensanium doesn't score, compare, colour-code or interpret them, never uses them for suggestions, never sends them to Ask and never shows them on Today. The card links to Disclaimers and safety, which says a questionnaire isn't a diagnosis.
- Apple gives HRV as SDNN, while Thryve gives RMSSD. Each is compared only with the person's own usual from the same source.
- **Profile › Wearable connections › Stop reading Apple Health** stops it at once and forgets what was read. Permission itself is removed in the iPhone's Settings › Health.
- Apple's rules for HealthKit (App Store Review Guideline 5.1.3) match Sensanium's own: no ads, no selling, no sharing, and a privacy notice that says what is read.

The **Wellness fund** isn't health data and isn't used for suggestions: it's a goal and amounts the person sets aside in their own account. It's stored apart from the journey, because "money not spent" can hint at a habit someone is leaving behind, and a concierge request about it carries only the goal. See [Wellness fund and the EU rules](wellness-fund.md).

**Weight** (Fitness) is health data, so tracking is off until the person turns it on, with a clear note that it's only shown back to them and never used for suggestions, and a way to stop and delete every entry. It can also be hidden everywhere, for people for whom seeing it doesn't feel good. **Your routine** (wake and bed times, work hours, commute length and how they travel) is personal but not health data; it never includes a place or address.

**Body measurements** (Fitness): height, and on each day's entry body fat, lean mass and waist next to the weight. They are health data, so they follow weight tracking (off until turned on, can be hidden or deleted) and shape suggestions only with their own switch, **Use my body measurements for suggestions**, which is off by default. BMI is calculated from height and shown as a number with general information; Sensanium never labels the person or uses BMI for suggestions.

**Your measurements** (Health, and links from Today, Fitness and Mind): any of 1,200 metrics the person chooses to log. They're health data the person enters. Each value is stored with only the metric, the day and the number, never free text. They're shown back against the person's own usual and shape suggestions only with **Use what I log for suggestions**, which is off by default, and then only the 48 metrics marked "Used for suggestions". Medical readings (blood pressure, glucose, blood oxygen, ECG, spirometry, cholesterol), home tests and screening questionnaire scores are **shown only**: no usual, comparison, threshold or advice, and never used. Journey and intimate items are **private**: never used or shared. See [Your measurements](measurements.md).

**Things the person asks Sensanium to leave out** (Health). These are health information the person enters, used only to leave things out of suggestions:

- **Doctor's guidance**: ticks for hard training, running and jumping, sauna and thermal baths, cold water, massage, and long trips or flights, with an optional last day. No reason, condition or free text is stored; the database rejects anything but the ticks and a date. Sensanium doesn't check or interpret it.
- **Allergies and intolerances**, from the 14 allergens EU food labels must show. Recipes say when they contain one, and meal requests and searches add words like "dairy-free", in text the person sees and can edit before sending. Sensanium never says someone has an allergy.
- **A medicine that affects heart rate**: Data & consent says the person can switch Heart off. Sensanium never asks which medicine.

See [how recommendations are chosen](intelligence.md), section 2e.

Also separately in the person's control: Mind check-ins (mood, energy, stress, and optionally how rested, focused and connected they feel, what shaped their day from a fixed list, and how the day went for each of their own goals); these are shown back as their own trends, go to Ask only in the summary the person chooses to share there, and are never scored against clinical thresholds; trips and treatments using health patterns (off by default); Journey urge levels and milestones in trips (its own switch, never used for treatments, off by default, never the written notes). An optional daily amount for "money not spent" on the recovery journey is only shown back to the person.

How consent works in the app:

- **Nothing is pre-ticked.** Onboarding lists the five types, unticked. People can also allow them later in **Profile › Data & consent**, or by ticking "Use what I enter to tailor my suggestions" when typing values in.
- **Switching a type off stops it being used immediately.** The values stay in the person's space until they delete them.
- **Sample data is fictional**, so it isn't personal data and the switches don't affect it. It is always labelled "Sample data". While it's on, it fills every tab, including Mind and Journey; the person's own data is kept apart, nothing from the sample is saved, and "Copy my data" contains only the person's own data.
- **Stored per person**, in `profiles.data_consents`, limited by the database to the five known types.

### Shown, but not interpreted (planned)

| Data | Safe way to use it |
|---|---|
| Blood pressure, blood oxygen, ECG and irregular-rhythm notifications, glucose, spirometry, cholesterol, urine strips, home tests, screening questionnaire scores | In the app today, as entered in Your measurements, marked "Shown only". Display the person's own values only. No usual, thresholds, alerts or advice, because interpreting them is a medical purpose. Never used for suggestions. The person can show them to a doctor. Sensanium still never receives lab results from a lab. |
| Lab results | See [Talking to a doctor](doctors.md). In a doctor session request, the person can tick "I'd like to discuss recent lab results" and brings them to the session. Sensanium never receives, stores or interprets them. The database rejects the flag for anyone but a doctor. |
| Menstrual cycle | Planned: its own switch, off by default, never shared, to fit training and energy suggestions to the cycle. |

### Not used

| Data | Why |
|---|---|
| Genetic data | The most sensitive category; in Germany the Genetic Diagnostics Act (GenDG) keeps health-related genetic tests with doctors. |
| Diagnoses, conditions, medications, medical records | Would push Sensanium towards a medical purpose and heavier obligations. Doctor's guidance keeps only what to leave out, never the reason. |
| Supplement recommendations | Close to medical advice, and health claims for foods and supplements are tightly regulated in the EU. |
| Predicting illness or relapse | A medical purpose. Sensanium explicitly doesn't do this. |
| Data of people under 16 | In Germany, people under 16 can't consent to this kind of service on their own. |

## Commitments

| Area | What Sensanium does | Status |
|---|---|---|
| Lawful basis | Explicit consent per data type and purpose (GDPR Art. 9(2)(a)); nothing pre-ticked; withdraw any time | In the app |
| Data minimisation | Daily values only; trips, treatments and Journey data only with their own switches; Recovery notes never read | In the app |
| Access and portability | **Data & consent › Copy my data** gives everything held about the person as JSON | In the app |
| Erasure | **Profile › Delete my data**; the backend deletes every row the person owns | In the app and backend |
| Sharing with professionals | Each professional is a separate controller; wellbeing and Recovery summaries go only if ticked; Recovery only to an addiction psychologist, never to other psychologists; never notes | In the app and backend |
| Security | Row-level security so each person can only read their own rows; server-only writes for requests and wearable data | In the backend (tested) |
| Location | Sensanium never reads location. The person may say which country and city they live in (never an address), only to show partner venues and professionals nearby and to know where bookings are open. The support-group finder and "Order nearby" open a map search in the person's own maps app, which uses their location there | In the app |
| Employers and insurers | With Sensanium for Work, an employer or insurer pays for the membership with a code. They never receive any of the person's data: only how many people use their code, and only for groups of 10 or more. The code is checked on the server; nobody signed in can read the list of codes | In the app and backend (tested) |
| AI | Ask Sensanium sees only what the person types, unless they switch on **Let Ask see my summary** (off by default, their explicit consent). Then a short summary goes with each question: readings against their usual (only the data types switched on), today's check-in, their week on Mind, today's suggestions, everyday measurements from today or yesterday, goals, food preference, allergies, doctor's guidance ticks and usual day. Never Journey records, notes, weight, readings shown only or private items, and the person can read the exact text on the Ask screen. The chat says it's an AI and who processes the question (OpenAI through Sensanium's server in the app; Claude by Anthropic on the visitor's own Claude account in the web preview), as the EU AI Act's transparency rules require from 2 August 2026 | In the app |
| EU hosting and processors | Supabase in an EU region; data processing agreements with Supabase, Thryve (Germany) and Resend | Before launch |
| Impact assessment | A data protection impact assessment (DPIA) for large-scale health data (GDPR Art. 35) | Before launch |
| Data protection officer | Required where a DPIA is required in Germany (§38 BDSG), whatever the team size | Before launch |
| Records and breaches | A record of processing; a plan to report breaches within 72 hours | Before launch |
| Retention | Delete raw wearable values after a set period (proposal: 13 months), keep only what the person keeps | Before launch |
| Medical device boundary | Decided (December 2026): Sensanium stays a non-medical wellbeing app and won't be certified as a medical device for now. It may store, show and share health information the person adds (for example doctors' notes or lab results as printed), and follow guidance they enter ("no hard training until…"; in the app since December 2026, with allergies). It never interprets readings or records, scores clinical questionnaires, checks medicines, predicts illness or relapse, or suggests care because of a reading. Each new feature is reviewed against MDCG 2019-11 | Ongoing |
| European Health Data Space | Wellness apps that claim interoperability with electronic health record systems will need a label (EHDS, Regulation (EU) 2025/327). Only relevant if Sensanium adds that. | Later |

## Sources

- [MDCG 2019-11, qualification of medical device software (European Commission)](https://ec.europa.eu/docsroom/documents/37581/attachments/1/translations/en/renditions/native)
- [Border issues: medical devices vs wellbeing and lifestyle apps (Taylor Wessing)](https://www.taylorwessing.com/de/interface/2019/bodytech/border-issues-medical-devices-wellbeing-and-lifestyle-apps)
- [EU AI Act transparency rules that took effect on 2 August 2026 (Morgan Lewis)](https://www.morganlewis.com/fr/blogs/sourcingatmorganlewis/2026/08/eu-ai-acts-transparency-rules-what-went-into-effect-on-2-august)
- [European Health Data Space Regulation (EUR-Lex)](https://eur-lex.europa.eu/eli/reg/2025/327/oj/eng)
- [EHDS and wellness applications (Inside Privacy)](https://www.insideprivacy.com/digital-health/ehds-series-4-the-european-health-data-spaces-implications-for-wellness-applications-and-medical-devices/)
