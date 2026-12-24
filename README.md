# Google Ads Landing Page Template

A conversion-focused landing page template for high-value home services, built from real Google Ads optimization work for a custom home builder. The business shown (Cedarline Renovations) is fictional.

**Live demo:** see the Vercel link in the About section of this repo.

## Why this page converts

| Feature | Why it matters |
|---|---|
| One offer, one goal | "Free Project Review" matches the ad headline, so Quality Score and conversion rate both benefit |
| Form above the fold | Visitors from ads can convert without scrolling |
| Lead qualification fields | Required location and project type, optional budget band, so the client can score leads |
| Project cards pre-select the form | One tap from a service card fills in project type |
| "Is this a good fit?" section | Filters out small jobs the client doesn't want to pay for |
| Mobile call bar | Sticky "Call Now" and "Free Review" buttons on phones |
| noindex, nofollow | Ad pages stay out of Google's organic index and never compete with SEO pages |
| dataLayer events | `generate_lead` and `project_card_click` ready for Google Tag Manager and Google Ads conversions |

## Tracking setup

1. Paste your Google Tag Manager container snippet in the `<head>` where the comment says.
2. In GTM, create a Custom Event trigger for `generate_lead`.
3. Fire your Google Ads conversion tag on that trigger.
4. Pass `project_type` and `budget_band` as variables to judge lead quality.

## How to reuse it

- Change the brand, phone number, city and service list.
- Keep the project types in the cards and the form dropdown matching exactly.
- Connect the form to the client's real form tool or CRM before running ads.

## Author

**Popy Akter**, SEO Manager and Google Ads specialist. Portfolio: https://popyakterseo.github.io/
