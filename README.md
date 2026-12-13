# Versalo landing page

One-page landing page for Versalo (a fictional Shopify translation app), built as a work sample.

- Plain HTML and inline CSS, no framework and no external requests, so it loads fast on mobile.
- Signup form with client-side validation (empty name, invalid email), inline errors and a success message without a page reload.
- On a valid signup it runs `window.dataLayer.push({event: "generate_lead", plan: "starter"})`.
- Title, meta description, Open Graph tags (title, description, image) and a canonical link.

Live: https://andriitech003.github.io/versalo-landing/
