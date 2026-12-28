# Google Ads Lead Magnet Landing Page

A premium, conversion-focused landing page for high-value home services (additions, second storeys, major renovations, legal suites). It uses a lead magnet ("Free 2027 Surrey Renovation & Addition Cost Guide") and a multi-step estimate quiz in place of a plain contact form. It is built from real Google Ads optimization work for a custom home builder. The business shown (Cedarline Renovations) is fictional and the photos are AI-generated.

**Live demo:** https://google-ads-landing-pages-five.vercel.app/

## Why this page converts

| Feature | Why it matters |
|---|---|
| Lead magnet offer | A free cost guide is a low-commitment yes for visitors who are still researching, so you capture leads that a "Book a consultation" form loses |
| 5-step estimate quiz | Easy one-tap questions first, contact details last. Each answer builds commitment before the form asks for an email |
| Instant estimate range | Gives an immediate reward for submitting, which lifts completion rate |
| Built-in lead scoring | Timeline + budget + phone given = hot, warm or nurture. The thank-you message and CTA change to match |
| Project cards pre-select the quiz | One tap on a project jumps straight to step 2 |
| "Is Cedarline right for you?" section | Filters out small jobs the client doesn't want to pay for |
| Exit-intent offer | Desktop only, shown once per visit, never after a lead |
| Mobile call bar | Sticky "Call Now" and "Free Cost Guide" buttons on phones |
| CASL consent checkbox | Required for email marketing to Canadian leads |
| noindex, nofollow | Ad pages stay out of Google's organic index and never compete with SEO pages |
| Fast loading | WebP images with mobile sizes (srcset), hero preloaded, lazy loading below the fold |

## Tracking (dataLayer events)

| Event | When it fires | Useful parameters |
|---|---|---|
| `quiz_start` | First answer or a project card tap | `project_type`, `source` |
| `quiz_step` | Every answer | `step`, `answer` |
| `generate_lead` | Form submitted | `project_type`, `project_size`, `budget_band`, `timeline`, `city`, `lead_quality` |
| `click_to_call` | Any phone link tapped | |
| `exit_offer_shown` | Exit-intent offer opens | |

Setup: paste your Google Tag Manager snippet where the `<head>` comment says, create a Custom Event trigger for `generate_lead`, and fire your Google Ads conversion on it. Send `lead_quality` as a value or a separate conversion so Smart Bidding learns from hot leads.

## How to reuse it

- Change the brand, phone number, cities and project types.
- Replace the illustrative price ranges in `BASE` and `MULT` (in the script) with the builder's real numbers.
- Connect the form to the client's CRM or email tool, and deliver the real guide PDF by email.

## Author

**Popy Akter**, SEO Manager and Google Ads specialist. Portfolio: https://popyakterseo.github.io/
