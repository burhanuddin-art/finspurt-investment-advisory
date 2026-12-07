# Finspurt Fortune 20: Demand Gen landing page

One self-contained file: `dg/index.html` (HTML, CSS and JS inline, no build step).

## Hosting
Repo: burhanuddin-art/finspurt-investment-advisory (public), served by GitHub Pages from `main` / root.
- Live: https://advisory.finspurt.com/dg/ (the github.io address redirects here)
- Custom domain: advisory.finspurt.com (DNS CNAME `advisory` → `burhanuddin-art.github.io`, set under Settings → Pages).
Editing `dg/index.html` and committing to `main` redeploys in about a minute.

## Angle URLs (copy changes via the ?angle= parameter)
- https://advisory.finspurt.com/dg/?angle=elite
- https://advisory.finspurt.com/dg/?angle=expert
- https://advisory.finspurt.com/dg/?angle=grow
- https://advisory.finspurt.com/dg/?angle=metaphor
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

## Conversion tracking (GTM-5BW7659T, Finspurt Active)
The page loads Google Tag Manager GTM-5BW7659T and sends no gtag calls of its own, so nothing is counted twice. The lead is sent to the Apps Script in the background (keepalive, up to 3 attempts), with a Try Again notice only if every attempt fails. After the lead webhook confirms Zoho accepted the lead, it pushes the same dataLayer events as promo.finspurt.com:

| dataLayer event | GTM tag it fires |
|---|---|
| `thank_you_page_view` | GA4 `generate_lead` (G-GPB9SSYGY9) |
| `Lead` | Google Ads conversion AW-18157955369 / k0PeCLrswbgcEKnSsdJD, plus Google Ads user-provided data (enhanced conversions) |

Both events carry `user_email`, `user_phone` (+91…), `user_first_name`, `user_last_name` and `enhanced_conversion_data`. `Lead` also carries `angle`, `lead_experience`, `lead_horizon`, `lead_surplus` and `questions`.
Page views, remarketing and the conversion linker come from the container's All Pages tags.
Extra interaction events with no tags attached: `form_start`, `cta_click`, `contact_details_submit`, `lead_question`.

