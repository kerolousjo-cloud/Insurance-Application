# CarePath (prototype)

Clickable prototype of a symptom-checker and care-booking platform. Single file, no build step, mock data only.

## Flow
Symptoms -> possible conditions and suggested specialty -> insurer -> in-clinic or online visit -> doctor -> booking.

## Roles
- **Patient:** symptom check, online or in-clinic booking, plan points used and left, appointments, ratings.
- **Provider:** appointments (complete, cancel, refund), referrals, lab and radiology requests, ratings.
- **Service center** (clinic, radiology center, lab): offers, promotion, insurer contracts.
- **Insurer:** applicant inbox (patients, providers, service centers), provider ratings, plans, promotion.
- **Directory, plans and offers, sign up.**

## Run
Open `index.html` in a browser. To host it, enable GitHub Pages (Settings > Pages > deploy from branch `main`, root).

## Not production-ready
- The symptom "AI" is simple keyword scoring, not a medical device and not a diagnosis.
- No backend, accounts or database; all data is mock and resets on reload.
- Payments are not implemented. Use a payment gateway; never handle card data yourself.
- A real build needs authentication, license verification, privacy compliance (health data), and clinical review of the triage logic.
