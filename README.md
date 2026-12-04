# Finspurt Fortune 20: Demand Gen landing page

One self-contained file: `dg/index.html` (HTML, CSS and JS inline, no build step).

## Hosting
Repo: burhanuddin-art/finspurt-investment-advisory (public), served by GitHub Pages from `main` / root.
- Live now: https://burhanuddin-art.github.io/finspurt-investment-advisory/dg/
- Planned custom domain: https://advisory.finspurt.com/dg/. Add a DNS CNAME `advisory` → `burhanuddin-art.github.io`, then set the custom domain under Settings → Pages.
Editing `dg/index.html` and committing to `main` redeploys in about a minute.

## Angle URLs (copy changes via the ?angle= parameter)
- https://burhanuddin-art.github.io/finspurt-investment-advisory/dg/?angle=elite
- https://burhanuddin-art.github.io/finspurt-investment-advisory/dg/?angle=expert
- https://burhanuddin-art.github.io/finspurt-investment-advisory/dg/?angle=grow
- https://burhanuddin-art.github.io/finspurt-investment-advisory/dg/?angle=metaphor
- Any other or missing value shows the neutral default.

Google Ads final URL suffix:
angle=elite&utm_source=google&utm_medium=demandgen&utm_campaign={campaignid}&utm_content={adgroupid}&adid={creative}

## Form flow
1. Name, mobile and email.
2. Three one-tap questions: experience, horizon and investible surplus.
3. Thank-you message.

The lead is sent after the last question. If the visitor stops at the questions, it is still sent after 90s idle or when they leave the page, marked "Questions: partial".

## Where leads go (configured in window.LP_CONFIG at the top of the file)
- Zoho CRM Web-to-Lead (crm.zoho.in). The lead's custom fields:

| Field | Holds |
|---|---|
| LEADCF5 | Attribution string, including angle= |
| LEADCF7 | GCLID |
| LEADCF8 | GBRAID |
| LEADCF9 | WBRAID |
| LEADCF21 | Campaign ID |
| LEADCF20 | Ad group ID |
| LEADCF22 | Ad ID |

  The Description holds the angle, experience, horizon and surplus.
- Google Sheet via the Apps Script endpoint (LEAD_ENDPOINT).
- Google Ads conversion AW-18157955369 / k0PeCLrswbgcEKnSsdJD, sent after the last question, with enhanced conversions (email and phone).
- dataLayer events: contact_details_submit, lead_question, lead_submit (with angle, lead_experience, lead_horizon, lead_surplus).

## Test before launch
1. Open each angle URL on desktop and mobile.
2. Submit a test lead with ?gclid=TEST.
3. Check the lead in Zoho (Description and ID fields) and as a new row in the Sheet.
4. Check the conversion in Google Tag Assistant.
5. Delete the test lead afterwards.

Compliance: copy is written to the SEBI IA advertising code, but the page needs BASL approval before ads point to it.
