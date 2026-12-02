# Sensanium Intelligence: how recommendations are chosen

Every suggestion in Sensanium comes from the person's own data and shows that data. None is random. The rules are deliberately simple and public, so anyone can check why something appeared. They are written out in full below and covered by automated tests in the app's code, which is kept private.

## 1. What the engine reads

| Signal | Source | Compared with |
|---|---|---|
| HRV (ms) | Apple Health (SDNN) in the iPhone app, or a wearable through Thryve (RMSSD) | The person's own average over the previous 14 days (at least 7 days, same source) |
| Resting heart rate (bpm) | Apple Health or a wearable | The person's own 14-day average |
| Sleep last night | Apple Health, a wearable or self-entered | 7-night average; nights under 6h 30m are counted |
| Steps | Apple Health, a wearable or self-entered | The person's usual daily steps |
| Bedtime | Wearable (sleep start) | The person's own 14-day average bedtime |
| Active minutes | Wearable | Daily average this week against the week before |
| Overnight breathing rate (per minute) | Wearable | The person's own 14-day average |
| Overnight skin temperature change (°C) | Wearable | The person's own 14-day average |
| Daylight minutes | Wearable or phone | Last 3 days against the 11 days before |
| Energy, stress, mood (1–5) | Optional Mind check-in | — |
| Recovery urge level (1–5) and journey day count | Optional Recovery check-ins and journey (trips only, separate opt-in) | — |
| Preferred activity and food | Profile | — |

Values the person types in take priority over device values for the same day. Missing values stay missing; nothing is filled in.

**Consent:** each type of the person's own data is used only after they switch it on in **Data & consent** (Sleep, Heart, Activity, Overnight signals, Daylight). Nothing is on until they choose, in onboarding, in Data & consent, or by ticking "Use what I enter" when typing values in. Switching a type off stops it being used straight away. Sample data is fictional, so it isn't personal data and isn't affected by the switches; it is always labelled. See [Health data and EU rules](health-data.md).

## 2. Readiness for effort today

| Result | When |
|---|---|
| **Take it easier today** | Any of these is true: HRV is 10% or more below usual; resting heart rate is 5 bpm or more above usual; sleep was under 6 hours; check-in energy is 2/5 or lower; check-in stress is 4/5 or higher; overnight breathing rate is 1.5 or more per minute above usual; overnight skin temperature is 0.5 °C or more above usual. Sensanium can't tell why readings change, so it only suggests an easier day and never names a cause. |
| **Well recovered** | HRV is no more than 5% below usual (or above it), resting heart rate is at most 3 bpm above usual, sleep was 7 hours or more, energy (if given) is 3/5 or higher, and active minutes this week are less than 40% above the week before. |
| **Steady** | Anything in between, including an otherwise recovered day after a jump of 40% or more in active minutes. |
| **Not enough data yet** | No sleep, heart or check-in data. |

Check-ins can only make a day easier. Feeling great never overrides data that says to take it easy.

## 2b. How you're doing, and your numbers (Today)

Today is built around what to do. It opens with the greeting, the wearable card until one is connected, a short **How you're doing** card, and then the day's suggestions. The **How you're doing** card shows the face, the headline and the summary sentence below, with one button, **See your numbers**. That opens a pop-up with the full card (all the parts below), today's readings against the person's own usual, the week's progress and how it works. **Your day, hour by hour** opens the timeline in a pop-up too (section 2d).

The full card sums up the day, using only the person's own data:

| Part | What it shows |
|---|---|
| Face | Their own mood if they checked in today (the same five faces as Mind); otherwise their readiness (well recovered, steady, take it easier). No face when there's no data |
| Headline | The readiness result from section 2 |
| Summary | One plain sentence: last night's sleep, HRV (or resting heart rate) against their usual, steps yesterday, their mood if they checked in, and how many suggestions are done |
| Sleep ring | Nights of 6h 30m or more out of the last 7 |
| Heart ring | HRV against the 14-day usual (full at or above usual); resting heart rate if there is no HRV |
| Activity ring | Steps yesterday against their usual daily steps |
| Mind ring | Today's mood check-in, out of 5 |
| Plan ring | Suggestions ticked off today |

Rings are filled only against the person's own usual, never against a target, and empty when there's no data. There is no health score. **The data** opens the readings and comparisons behind it.

## 2b-2. Your week (top of Mind)

The top of Mind shows how the person's week is going, from their own check-ins only: the last 7 days against the 7 days before.

| Part | What it shows |
|---|---|
| Face | The average mood of the last 7 days, rounded, as one of the same five faces as the check-in |
| Headline | "You're doing great" (mood average 4 or more), "You're doing well" (3.4 or more), "A mixed week" (2.6 or more) or "A harder week" |
| Sentence | The mood average this week, and whether it's up, down or about the same as the week before (a change of 0.3 or more counts), plus up to two other clear changes (0.5 or more) in plain words, for example "Stress is lower" or "you've felt more connected" |
| Details | Each answer (mood, energy, stress, rested, focus, connected) this week against last week, in a pop-up |

It needs at least 3 check-ins in the last 7 days; until then the card says so. It never scores anything, never uses clinical words, and on a harder week it points gently to the support options on the same page.

## 2c. Overall health summary (Health) and urge patterns (Journey)

**Your last 3 months** on Health shows monthly averages for the three most recent months (the current month marked "so far"; before the 7th of a month, the three months before it instead). Each reading is compared only with the person's own earliest month in the window. There is no score, no verdict and no reason given for a change: the card says "A trend doesn't identify illness or say why a reading changed."

| Row | Monthly value | Mentioned in the summary sentence when the change is at least |
|---|---|---|
| Sleep a night | average sleep | 10 minutes |
| Bedtime | average time asleep | 10 minutes earlier or later |
| HRV | average HRV | 2 ms |
| Resting heart rate | average | 1 bpm |
| Steps a day | average | 500 steps |
| Active minutes a day | average | 5 minutes |
| Daylight a day | average | 5 minutes |
| Mood (1–5) | average of the day's latest mood check-in | 0.3 |
| High-stress days | share of check-in days with stress 4/5 or higher | 10 points |
| Suggestions done a day | ticked-off suggestions ÷ days in the month | shown in the table only |

A month needs at least 7 days with a value (7 check-ins for Mind rows) to get an average; otherwise it shows "–". The sentence names up to four changes, in the order sleep, HRV, resting heart rate, steps, mood, high-stress days, bedtime, active minutes, daylight; smaller changes show as "same". The card appears once at least one reading has two months to compare.

**Notice your patterns** on Journey shows the average urge level (1–5) for each of the last 8 weeks, strong-urge days (4 or 5) in the last 4 weeks and the 4 weeks before, and the number of check-ins. It uses urge levels only, never written notes, and makes no prediction.

## 2d. Your routine: what Sensanium learns, and fitting the plan into the day

**What it learns.** Plain statistics over the person's own recent data, each shown with what it came from on Today under **What Sensanium has learned**. Nothing comes from other people's data.

| Learned | From | Needs at least |
|---|---|---|
| Usual bedtime | the middle of the last 14 nights' bedtimes | 7 nights |
| Usual wake time | the middle of bedtime plus sleep, last 14 nights | 7 nights |
| Most active days | weekdays with average steps 15% or more above the person's own average, last 8 weeks (up to 2) | 28 days of steps, 3 of each weekday |
| Usual check-in time | the middle of the last 30 days' Mind check-in times | 5 check-ins |

**What the person tells it (optional).** Wake and bed times, the days they work or study, when work starts and ends, how long the commute takes each way and how they travel (train, bus or tram, car, bike, walk). Never where they live or work. It's asked in onboarding (step 3, can be skipped) and changed any time from **Your day** on Today. What they set wins over what was learned.

**Fitting the plan.** Each of today's suggestions gets a time and a place type, shown on its card, and a reason, shown in its **Sensanium Insight** pop-up and in the **Your day** timeline:

| Suggestion | Work day | Day off |
|---|---|---|
| Training | After getting home (+20 min) if it fits before winding down; otherwise before leaving; otherwise a short session at lunch near work | Mid-morning (10:00) |
| Long travel day (2 hours or more of commuting) | Training is capped at **30 minutes, near home**, and the card says why | – |
| Breathing pause | On the train or bus if the commute is 15 minutes or more; otherwise on getting home | Afternoon |
| Daylight | At lunch (12:30), near work | Midday |
| Breakfast / lunch / dinner | Before leaving / 12:30 / soon after getting home, not before 18:00 | 15 min after waking / 12:30 / 18:30 |
| Wind-down | 45 minutes before bedtime (75 when the plan says to wind down earlier) | Same |

Without a routine, times follow the learned sleep window; with neither, no times are shown and Today invites the person to set their routine. Calendar connection is planned, not built. Real machine learning would need much more data and has to stay explainable here: until then the rules above are the "learning", and they're tested.

## 2e. Doctor's guidance and allergies: what the person asks Sensanium to leave out

**Your doctor's guidance** (Health). If a doctor asked someone to avoid something for a while, they can tick it, with an optional last day: 2 weeks, 6 weeks, 3 months, a date, or until they remove it. Quick choices ("After an injury", "During pregnancy", "After an illness", "After surgery") only tick the usual boxes, and the person changes them to match what their doctor said. Only the ticks and the date are kept, never the reason; the database rejects anything else. Sensanium doesn't check or interpret the guidance, and every place it shows says so.

| Ticked | What changes | Where |
|---|---|---|
| Hard training | A well-recovered day gets a moderate session instead of a hard one: "Your readings look good, but you asked to keep it moderate." Food then doesn't follow a harder session either | Today's plan, Fitness |
| Running and jumping | If running is the preferred activity, the session is the next one instead (cycling, swimming, strength or walking); runs are left out of trip activities | Today's plan, Fitness, Trips |
| Sauna and thermal baths | No sauna or thermal baths in matched treatments or trip activities | Treatments, Trips |
| Cold plunges and cold water | No cold plunge in matched treatments; no cold-water swimming in trip activities | Treatments, Trips |
| Massage | No massage in matched treatments | Treatments |
| Long trips and flights | Only trips reached without flying | Trips |

A suggestion changed by the guidance shows it as the first piece of evidence ("Guidance: no hard training · until 15 Dec", source "Your doctor's guidance") and adds to the rule: "You asked Sensanium to leave out hard training until 15 Dec, so it does. Sensanium doesn't check or interpret guidance; ask your doctor if you're unsure." The readings are still shown. Guidance that doesn't change a suggestion adds nothing to it. The full treatments list still shows every treatment, with the left-out ones greyed and marked "Left out of suggestions by your guidance". Fitness, Treatments and Trips show a one-line note while the guidance applies there. After the last day, suggestions go back to normal and Health says the guidance ended.

**Allergies and intolerances** (Health › Food notes). The person picks from the 14 allergens EU food labels must show (Regulation (EU) No 1169/2011, Annex II). Sensanium's own recipes list what they contain; a recipe with one of them opens with "Contains milk, which you avoid", a simple swap where there is one, and "Always check the labels of what you buy". Meal-prep requests and searches add words like "dairy-free" in front of the meal, in text the person can see and edit before sending. Sensanium doesn't check what restaurants, hotels or shops serve, and says to tell them yourself.

**Hide weight.** Weight can be hidden everywhere, from the weight card's menu or the profile. Fitness then shows no weight and no prompt to start tracking. Entries stay until the person deletes them.

**A medicine that affects heart rate.** Data & consent notes that some medicines change heart rate, and that the person can switch Heart off so suggestions don't use it. Sensanium never asks which medicine.

## 3. Today's plan (shown as "Tailored to you today")

| Area | Suggestion | Triggered by |
|---|---|---|
| Activity | Strength session at the gym (or interval run, tempo ride and so on, from the preferred activity) | Well recovered |
| Activity | Moderate session (brisk walk, easy run, yoga) | Steady |
| Activity | Keep it light: easy walk or gentle stretching | Take it easier today |
| Food | Protein-rich lunch that fits the food preference | A harder session was suggested |
| Food | Steady-energy breakfast, coffee before noon | Slept under 6h 30m |
| Food | Simple, earlier dinner | Neither of the above |
| Sleep | Wind down 30 minutes earlier | 3 or more of the last 7 nights under 6h 30m |
| Sleep | Aim for your usual bedtime tonight | Went to bed an hour or more later than the 14-day usual (and fewer than 3 short nights) |
| Sleep | Keep your usual bedtime | 7-night average of 7 hours or more |
| Calm | 3-minute breathing pause | Stress 4/5 or more today, on 3 or more of the last 7 days, or a take-it-easier day |
| Activity | 20 minutes of daylight today (at lunch on a work day) | Daylight over the last 3 days under 30 minutes a day and less than half the usual |
| Commute | Cycle to work instead of walking | A work day, well recovered, and the person usually walks to work (60 minutes or less) |
| Commute | Take the longer way to work on your bike (about 10 extra minutes) | A work day, well recovered, and the person usually cycles |
| Commute | Ride to work at an easy pace, or take the bus or train | A work day, a take-it-easier day, and the person usually cycles |
| Commute | Get off one stop early and walk the rest (or park about 10 minutes' walk away) | A work day by bus, train or car, not a take-it-easier day, and either well recovered or 20% or more below usual steps yesterday |
| Sleep | Phone away 30 minutes before bed | Screen time tagged in 3 or more of the last 7 Mind check-ins. When "wind down earlier" also fires, the screen-time data joins that card instead |
| Calm | Reach out to someone today | Feeling connected rated 2/5 or lower on 3 or more of the last 7 Mind check-ins |
| Activity | Strength first (for example "Moderate strength session" instead of an easy run) | Body measurements switched on, lean mass 1 kg or more lower than about 8 weeks ago, and not a take-it-easier day |
| Activity | A 15-minute walk after dinner | Body measurements switched on, the goal "Lose weight", body fat 1.5 points or more higher than about 8 weeks ago, and not a take-it-easier day |

**From body measurements.** Weight, body fat, lean mass and waist come from what the person logs on Fitness (or later a smart scale). They shape suggestions only when the person switches on **Use my body measurements for suggestions**, never while weight is hidden, and only by comparing the latest value with one at least 7 weeks earlier. BMI is shown as a number with the WHO's adult ranges as general information, never as a label for the person, and is never used for suggestions.

**From the routine.** The commute suggestions use only what the person told Sensanium about their usual day (how they travel and how long it takes, and which days they work), never a place or address. They never appear on a day off, and none of the more-effort ones appear while the person's doctor's guidance leaves out hard training. The evidence shows the commute ("Your commute: 25 min by bike · work day today") next to the readings, and the rule says to travel the usual way if cycling isn't safe or possible.

**From what you log** (Your measurements). With **Use what I log for suggestions** switched on (off by default), metrics the person logs from the 1,200-metric catalogue add suggestions. Each comes from a published rule: water under 1.5 L, fibre under 25 g, a bedroom above 21°C at bedtime, an hour or more of sitting without a break, indoor CO₂ of 1,000 ppm or more, and so on. Each shows the value and the rule. Up to two go on Today, after the rest of the plan and from different areas. One is never shown when it repeats a suggestion already there (screens before bed, calm, reaching out), and ones that ask for effort never appear on an easier day. Logging feeling unwell, pain of 6 or more, soreness of 7 or more, readiness of 3 or less, or 7 or more exercise days in a row leaves out hard training for the day, and the activity card shows that value. Medical readings, home tests, screening scores and private Journey items never reach these rules. Readings the plan already uses (resting heart rate, HRV, sleep, bedtime, steps, active minutes, overnight breathing rate and temperature, daylight) count like a wearable value when the person logs them there. The full list of rules is in [Your measurements](measurements.md). These rules are covered by automated tests in the app's private code.

When the wind-down suggestion fires and bedtime was an hour or more later than usual, the bedtime is shown as extra evidence.

**Pictures and links.** Only actions you'd go somewhere for have a photo: the gym, a yoga class, a pool and meals. Walks, bedtime, winding down, breathing and daylight have none. Every action has one to three ways to do it: a guided routine that plays inside the app (home strength workout, yoga flow, gentle stretching, running warm-up, wind-down routine), a recipe inside the app that fits the food preference, a meal-prep request typed into Ask, Sensanium's guided breathing, or a map search nearby (gym, park, pool, yoga studio, running track, walking trail, cycling route, places to order the meal). Where a preview or browser blocks opening another app, the button shows the words to search for and the link to copy instead of doing nothing. Links are built only from the action and the person's food preference, never from their health data, and none says an activity or food treats or improves anything. Ticking an action off shows a short animation, and a cheer when the whole plan is done.

## 4. Trips and Treatments: only what the data points to

The **Trips** tab (once called Explore, then Escapes; "escape" was dropped because it can be a trigger word for people leaving a habit behind) holds wellness trips, and the **Treatments** tab holds treatments. It never shows general lists, search results or ads. Every trip and treatment appears only because a rule below fired, and the card shows the data and the rule. **Partner venues never change the matching.** Treatments can be booked at partner venues, and Sensanium earns 15% from the venue (see [Partner venues](partners.md)). Matching and its order use only the rules below, exactly as before partners existed, and booking requests carry only what the person types. Matched trips and treatments stay hidden until the person turns on **Use my health patterns for trips and treatments**. Every treatment can still be found nearby from the Treatments tab's full list, which uses no data. Journey data (the tab once called Recovery) has its own switch, **Include my journey check-ins**, which is off by default and works only when the first switch is on.

**Trips and stays: matched to a place**

Trips are matched in two steps. First, the person's data decides **why** a trip makes sense. Each need below fires only from their own data and shows that data on the card:

| Need | Fires when | What the place must offer |
|---|---|---|
| Rest | 4+ of the last 7 nights under 6h 30m, or a 7-night average under 6h 30m (a bedtime an hour or more later than usual is shown too) | Quiet nights and slow mornings |
| Calm | Stress 4/5+ or mood 2/5 or lower on 3+ of the last 7 days (screen time tagged on 3+ days is shown too) | Quiet, nature and fewer screens |
| Daylight | Daylight over the last 3 days under 30 minutes a day and less than half the usual | Sunny days in the current month |
| Easy pace | HRV 10%+ below usual, resting heart rate 5+ bpm above, or overnight breathing rate or skin temperature clearly above usual | Gentle days; short travel ranks higher |
| Movement | Well recovered, and averaging 8,000+ steps or 45+ active minutes a day | Room to move every day |
| People | Feeling connected to people 2/5 or lower on 3+ of the last 7 days | Sociable stays and shared activities |
| Steady routine *(Journey switch)* | Urge 4/5 or higher on 2 or more of the last 7 days | Calm routines, away from nightlife |

Then Sensanium picks **where**, from 13 destination types across Europe, from the Black Forest and Gastein Valley to Madeira, La Palma, Portugal's southwest coast, Crete, Porto, the Dolomites, Lake Bled, Provence, Finnish Lakeland, Norway's fjords and the Scottish Highlands. Each has a country, the kind of hotel the concierge looks for, things to do, a vibe, the months it suits and how far it is. A place is shown only if it is in season this month and offers something for at least one need. Places are ranked by:

1. how many of the person's needs they offer something for (3 points each);
2. activities that match their favourites in the profile (1 point each, up to 2), which are also listed first;
3. their goals (for example "Sleep better" goes with Rest, "Move more" with Movement; 1 point each, up to 2);
4. travel: when readings suggest an easier pace, short travel gains 2 points and a flight loses 2;
5. screen time tagged on 3+ days: places with few screens gain 1 point.

The top 3 are shown. Each card shows the place and country, its vibe, the kind of stay, what to do (favourites first), the season, the travel time, and **Why it matches you**: each need with its data, matching activities, goals, and the food preference (the concierge asks the hotel to cater for it). Photos are illustrative, except where a card names the place in the photo: Madeira has a gallery of five real photos of the island, plus one illustrative photo of the kind of room, each with its photographer and licence. These are destination types, not bookings or partner hotels: the concierge finds a matching hotel on request. If any match used Recovery data, the whole idea is treated as Recovery-based and its reason is never shared in an inquiry.

| Day out | Shown when |
|---|---|
| Mark your milestone with a calm day out *(Journey switch)* | Within 3 days of reaching 30, 60 or 90 days, 6 or 9 months, 18 months, or each year from 1 to 10 years on the journey |

**Treatments nearby**

Treatments use the same needs as trips (Recovery data never) and open a map search near the person. Sensanium books nothing and earns nothing from them.

| Treatment | Offers something for | Notes |
|---|---|---|
| A sauna session | Calm, Rest | Left out when readings suggest an easier day |
| A massage | Movement, Calm | |
| Thermal baths | Rest, Calm | Left out when readings suggest an easier day; ranks higher for swimmers |
| A gentle yoga class (yin or restorative) | Easy pace, Calm, Rest | Ranks higher for people who like yoga |
| An easy swim | Easy pace, Movement | Ranks higher for swimmers |
| A cold plunge | Movement | Left out when readings suggest an easier day |

They are ranked like trips (needs covered, then favourite activities and goals) and up to 3 are shown. Every treatment card says it isn't a treatment for any condition, and heat and cold treatments add: check with a doctor first if you have a health condition or are pregnant.

**Meals** are in Today's plan, not in Trips or Treatments. **Make this meal yours:** the meal in the plan has three buttons. **Ask for a meal-prep plan** opens Ask with a request already typed in, using only the meal and the person's food preference (for example "a 5-day meal-prep plan of protein-rich vegetarian bowls, with a shopping list"), never their health, check-in or Recovery data; nothing is sent until they tap send. **Find recipes** and **Order nearby** open a web search or a map search outside Sensanium. Sensanium sells no food and earns nothing from these links, and no meal is described as treating or improving anything.

**Request a personalised stay:** every trip, stay or day-out card has a button that opens the concierge inquiry, with the matched place already filled in. The person chooses where (surprise me, close to home, Europe, further away, plus an optional place), a budget range, how long, an optional departure date, guests (solo, couple or a group with its size), and what to arrange (accommodation only, stay and activities, or the complete experience). They add notes, their name and email, and agree to be contacted. The inquiry contains only those answers. The data behind the suggestion is added only if they tick "Include why this was suggested", and never for Recovery-based ideas.

**Wellness fund requests:** when someone reaches their Wellness fund goal, "Plan it with the concierge" opens the same inquiry with the goal as the idea and the budget pre-selected from what they saved. It carries no health or Journey data. For a massage or spa day goal, **Book a treatment** also opens the partner venues (not when the person's guidance leaves that treatment out). The fund itself never decides what Trips suggests.

**Something good this week (Today):** at most one booking idea a day, after the plan. Rule: take the treatments matched above, in their order, skip any the person's doctor's guidance leaves out, and show the first that has a partner venue near the person (their city, then their country). If none, show the first matched trip. Nothing is shown when **Use my health patterns for trips and treatments** is off, when nothing matches, or where bookings aren't open in the person's country. Easier-day rules already leave heat and cold out of the matches. The card's Sensanium Insight shows the same data and rule as the matched treatment or trip. Commission, sponsor perks and ratings never enter this rule.

**Recovery data:** only the 1–5 urge levels and the journey's day count are used. A rating saved after "Ride out a craving" is stored as an urge level too. The optional daily amount for "money not spent" is only shown back to the person and never used for suggestions. Notes the person writes (triggers, coping actions, reflections, support contacts) are never read for suggestions. Recovery-based ideas say they aren't treatment and point to the person's support contact or a professional.

## 5. What every suggestion shows

Cards are kept simple so people can see what to do at a glance: what to do, when, one plain sentence, ways to do it and a tick. The numbers are one tap away:

- **Sensanium Insight** opens a pop-up with when it fits the day and why, each data point with its comparison and source under "Based on your data" (for example "HRV: 58 ms · 12% above your 14-day average (Sample data)"), then the rule under "How it was worked out". The same pop-up is on Today, Fitness, Treatments and Trips cards.
- **Sample data** is always labelled "Sample data · fictional readings, not yours". Evidence from sample check-ins says "Sample data", never "Your check-in".

**Sample data across the app:** one switch turns it on for every tab. It holds about four months of fictional readings, Mind check-ins with tags and goals, reflections, ticked-off suggestions and a journey with urge check-ins. The last 14 days are fixed so the two scenarios behave as described; older days follow a slow trend (well recovered: more sleep and steps over the months; needs recovery: a good start, then a slide in the last weeks). While it's on, a banner shows on every tab, and anything the person changes stays in the sample and disappears when it's turned off. Their own data is untouched, isn't mixed with the sample, and is the only thing in "Copy my data".

## 6. Professional support: what a session request can share

People can ask for time with a doctor, a trainer, a psychologist (everyday mental wellbeing and therapy) or an addiction psychologist, paid by the hour. This isn't a recommendation: the person chooses to ask, and Sensanium never suggests a professional because of a reading. The profiles and hourly rates in the prototype are labelled samples until real, verified professionals are signed. These rules are covered by automated tests in the app’s private code.

**Doctors on Health, psychologists on Mind, addiction psychologists on Journey.** The **Talk to a psychologist** card on Mind lists stress and burnout, worry and anxiety, low mood, a busy mind at night, relationships, grief and loss, big life changes, and confidence; these psychologists never receive Journey data. Both cards are kept short: a one-line header, reasons to swipe through, one button, and the details in sheets (a reason's detail, and "How it works and your rights"). The **Talk to a doctor** card lists the reasons people come to a doctor (sleep that isn't getting better, heart rate or blood pressure, stopping smoking or vaping, managing weight, tiredness, stress or burnout, drinking less, whether training, sauna or cold water is safe, blood test results, health before a trip, a check-up). Tapping one opens the doctors with that reason chosen as the request's topic. The list is general information the person picks from: it never appears because of a reading, never names a medicine and never says what a reading means. Trainers are on Fitness. The **Talk to an addiction psychologist** card on Journey lists cravings and urges, stopping smoking or vaping, drinking less or stopping, using substances less or stopping, gambling, getting back on track after a slip, stress or low mood, new routines, and support for family and friends. It says when a doctor is needed too: for medicine, or to stop heavy daily drinking safely. It never appears or changes because of urge levels. The EU rules are in [Talking to a doctor](doctors.md) and [Talking to an addiction psychologist](psychologists.md).

| What the request contains | When |
|---|---|
| Topic, how to meet, session length and number, times, notes, name and email | Always: these are the person's own answers. Consent to be contacted is required. |
| Estimated total | Hourly rate × session length × number of sessions, for example €110 × 1 hour × 3 sessions = €330. "Not sure yet" shows no total. Nothing is charged in the prototype. |
| Wellbeing summary | Only if "Share a summary of my recent data" is ticked: the data types the person allowed in Data & consent (sleep and bedtime, HRV, resting heart rate, steps and active minutes, overnight signals, daylight) compared with their usual, short nights and high-stress days this week, and today's energy and stress check-in. |
| Recovery summary | Only if "Share my Recovery summary" is ticked, and only to an addiction psychologist: the journey's day count, strong-urge days (4/5 or higher) in the last 7 days and the number of Recovery check-ins. Never what the person wrote. |
| Lab results | Only with a doctor, and only as a note that the person would like to discuss recent results and will bring them to the session. Sensanium never receives, stores or interprets lab results. |

Every request screen says it isn't for emergencies and to call the local emergency number if someone is in danger.

## 7. What Sensanium does not do

- It doesn't diagnose, score health risk, or claim that an activity, food or trip treats or improves a condition (for example blood pressure).
- It doesn't ask for diagnoses or medicines, and it doesn't check or interpret the doctor's guidance someone enters: it only leaves out what they ticked.
- It doesn't use HRV from different devices or metrics as if they were the same: baselines use one source only.
- It doesn't share health data with partners or use it for ads.

These thresholds are product rules for a wellbeing app. They are not clinically validated, and they will be reviewed with domain experts before launch.
