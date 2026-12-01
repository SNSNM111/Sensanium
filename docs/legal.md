# EU legal compliance: what's in place, and what's needed before launch

Sensanium has three legal documents in the app, plus the safety page:

- [Terms of use](legal/terms.md)
- [Privacy notice](legal/privacy.md)
- [Legal notice](legal/legal-notice.md)
- [Disclaimers and safety](disclaimers.md)

They're written in plain English and assume the business is established in the Netherlands. They're drafts for the prototype: the company details are placeholders, and a lawyer must check the text before launch. This page maps each EU law to where the app covers it, and lists what's still open. It's a summary to prepare for legal advice, not legal advice.

## Where people find the documents

- **Before starting:** the sign-up and on-device start screens say "By continuing, you agree to the Terms of use and confirm you've read the Privacy notice", with both one tap away. The welcome screen links to both too.
- **Health data stays separate.** Accepting the terms is not consent to health data. That consent is given per data type in **Data & consent**, as GDPR requires (consent can't be bundled with a contract).
- **Proof of acceptance:** the version and the time are saved on the profile (`terms_version`, `terms_accepted_at`) when someone finishes onboarding. Profile shows "You accepted the terms of [date]".
- **Always available:** Profile › Legal and safety (Terms of use, Privacy notice, Legal notice, Disclaimers and safety), and links on the disclaimers page.
- **Company details:** set at build time with `--dart-define`:
  - `COMPANY_NAME`, `COMPANY_ADDRESS`, `CONTACT_EMAIL`;
  - `KVK_NUMBER`, `VAT_NUMBER`;
  - `DPO_CONTACT`, `RESPONSIBLE_PERSON`.

  Until they're set, the documents say "added before launch" and show a prototype banner.
- **Editing:** when the terms change, the version changes too, so people accept the new one.

## Law by law

| Law | What it asks | Where Sensanium covers it | Still to do before launch |
| --- | --- | --- | --- |
| **GDPR** (EU) 2016/679 | Information on processing (Art. 13); explicit consent for health data (Art. 9(2)(a)); the person's rights | Privacy notice (every Art. 13 item); one switch per data type; Copy my data, Delete my data, Delete my account | Appoint a data protection officer (Art. 37(1)(c): health data at scale is a core activity). Do a data protection impact assessment (Art. 35). Keep a record of processing (Art. 30). Sign processor agreements (Art. 28) with Supabase, the email service, the AI provider and the wearable partner. Check transfers. Use EU hosting. Have a breach procedure (Art. 33 and 34). |
| **ePrivacy Directive** 2002/58/EC, Art. 5(3) | Consent for storage on the device, unless strictly necessary | Only storage the app needs; no analytics, tracking or ad cookies, so no cookie banner (Privacy notice §8) | Keep it that way. Any analytics later needs consent. |
| **Medical Device Regulation** (EU) 2017/745 | Software with a medical intended purpose is a medical device | The intended purpose is stated as wellbeing only, not diagnosis, prevention, monitoring or treatment (Terms §2). No health claims. Medical readings are shown, never interpreted. | Keep marketing in line (no prevention claims). |
| **AI Act** (EU) 2024/1689 | Tell people they're talking to AI (Art. 50, from 2 August 2026); AI literacy for staff (Art. 4, since 2 February 2025) | Ask says it's an AI; Terms §6 | Short AI literacy training for anyone running Ask. |
| **Consumer Rights Directive** 2011/83/EU, as amended by the Omnibus Directive (EU) 2019/2161 and Directive (EU) 2023/2673 | Pre-contract information; marketplace information (Art. 6a); 14-day withdrawal; a withdrawal button for online contracts (Art. 11a, from 19 June 2026) | Terms §1, §8 and §10; Legal notice | Build the withdrawal and cancellation buttons with paid membership; send a confirmation on a durable medium. |
| **Digital Content Directive** (EU) 2019/770 | Conformity, updates, remedies, changes to the service | Terms §12 | None for the prototype. |
| **Unfair Contract Terms Directive** 93/13/EEC | Plain, fair terms; no unfair exclusions | Plain language; liability not limited beyond the law (Terms §13); 30 days' notice of changes (Terms §15) | Lawyer review. |
| **Unfair Commercial Practices Directive** 2005/29/EC (with Omnibus) | Ranking parameters, labelled paid placement, no fake reviews | Terms §8 (ranking by your city, then your country, each in a fixed order); private "How was it?" ratings, never published; commission stated at booking; "Included by" perks never change the order | Verified reviews only, if added. |
| **Platform-to-Business Regulation** (EU) 2019/1150 | Clear terms for business users (venues), ranking, complaints | [Partner venues](partners.md) | Partner terms before the first venue signs. |
| **Digital Services Act** (EU) 2022/2065 | Points of contact (Art. 11 and 12); terms on content (Art. 14); notice and action (Art. 16); reasons for restrictions (Art. 17) | Terms §11 and §17; Legal notice | Small enterprises are exempt from the marketplace duties (Art. 29); check again as Sensanium grows. |
| **e-Commerce Directive** 2000/31/EC, Art. 5 | Provider details | Legal notice | Fill in the company details. |
| **Price Indication Directive** 98/6/EC | Prices including VAT | Terms §8 and §10; example prices labelled | Real prices from venues. |
| **Package Travel Directive** (EU) 2015/2302 | Rules for selling package holidays | Stay inquiries are requests only (Terms §9) | Check again before selling travel. |
| **Payment Services Directive** (EU) 2015/2366 | Licence to hold or move others' money | Sensanium holds no money (Terms §8 and §9; [Wellness fund](wellness-fund.md)) | A licensed payment provider, if payments ever run through the app. |
| **European Accessibility Act** (EU) 2019/882 | Accessible e-commerce services (since 28 June 2025) | Large text, labelled buttons, screen-reader labels | Microenterprises are exempt; do an accessibility check before growing past that. |
| **Rome I** (EC) 593/2008, **Brussels I bis** (EU) 1215/2012 and the end of the ODR platform (Regulation (EU) 2024/3228) | The consumer keeps their own country's protections and courts; no ODR link needed after 20 July 2025 | Terms §16 | Decide whether to join an ADR body (for example De Geschillencommissie). |

## Sensanium for Work and more countries

- **Employers and insurers** pay for memberships with a code. They are not a party to the person's data: they see only how many people use their code, and only for groups of 10 or more (a `sponsor_usage` view the team reads; nobody signed in can see it). Codes are checked only on the server (`redeem_sponsor_code`), with 10 wrong tries a day at most. Terms §10 and the Privacy notice cover it.
- **Before the first employer signs:** a written agreement that rules out asking for individual data, and a check that a count of 10 can't single anyone out in small teams. If an employer pays, look again at whether the membership is still a consumer contract (it is, between the person and Sensanium).
- **More countries:** bookings open country by country (now the Netherlands and Germany, Berlin). The documents are written for a Dutch company and EU consumers; Rome I and Brussels I bis keep each person's own country's protections (Terms §16). Before opening a country, check its consumer and health-advertising rules and add a translation. The Legal notice and Terms will pick the person's country version once there's more than one.

## Before launch, in short

1. **Company and details.**
   - Register the company.
   - Set the company details (`--dart-define`).
   - Have a lawyer review the three documents.
   - Add a Dutch translation.
2. **Data protection.**
   - Appoint a data protection officer.
   - Do a data protection impact assessment.
   - Keep a record of processing.
   - Sign processor agreements and assess transfers.
   - Host in the EU.
   - Set up a breach procedure.
3. **Partners and professionals.** Sign partner terms with each venue (P2B) and agreements with each professional, with professional checks.
4. **Paid membership.** When it starts:
   - VAT pricing (and VAT One Stop Shop for other EU countries);
   - the withdrawal and cancellation buttons;
   - order confirmations by email.
5. **AI and complaints.**
   - AI literacy for the team.
   - A notice-and-action inbox for reports.
   - A decision on ADR.
