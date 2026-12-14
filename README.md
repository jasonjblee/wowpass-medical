# WOWPASS × Medical Travel Korea — Clinics WOWPASS users choose (prototype)

Live: https://jasonjblee.github.io/wowpass-medical/

Mobile in-app prototype: per-language TOP 10 clinic lists with category tabs, one-page clinic detail, and a 3-step booking request with a one-tap LINE / WhatsApp / WeChat hand-off.

- Lists are ranked by WOWPASS card payments over the last 12 months (aggregated counts only). Categories with few payments are filled with highly rated clinics.
- Clinic information, photos and reviews: Medical Travel Korea (snapshot of 2026-12-14). Clinic details load lazily from `data/<id>.json`.
- Booker details shown in the form are synthetic samples. Nothing is submitted anywhere.
- Language: add `?lang=en|ja|ko|zh-CN|zh-TW` to the URL.
