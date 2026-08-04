GLP-1 Quiz — Horizon Theme

This repository contains a fully functional Shopify **Horizon** theme. The accompanying `.zip` archive can be uploaded to any Shopify development store as-is (Online Store → Themes → Add theme → Upload zip file) and previewed or published without any additional build step.

## Quiz source code

The full source for the 8-step GLP-1 quiz — including markup, styling, tracking (GTM + Meta Pixel), optional client-side PII hashing, and the Klaviyo Client Subscriptions API integration — lives in a single self-contained section file:

[sections/glp1-quiz.liquid](sections/glp1-quiz.liquid)

## Adding the quiz to a page

1. Upload and publish (or preview) the theme.
2. In the Shopify theme editor, add the **GLP-1 Quiz** section (found under **Custom**) to any page or template.
3. Configure the section settings:
   - **Layout** — `Section (in-page)` or `Fullscreen (cover viewport)`
   - **Final redirect URL** — e.g. `https://ledisa.com/products/glp-1`
   - **Klaviyo Public API key** and **List ID**
   - Toggles for PII hashing and email/SMS consent

No external libraries, quiz builders, or frameworks are used — everything is plain HTML, CSS, and vanilla JavaScript.
