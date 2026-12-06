# Value Digital — Canva Pro

Arabic, responsive storefront for Canva Pro subscription requests.

## Included
- RTL Arabic landing page with annual and 3-year plans.
- Order form collects email, WhatsApp number, and selected plan.
- No payment is collected on the site; customer is contacted on WhatsApp and pays after activation.
- Form delivery uses FormSubmit AJAX to `khbtbtaa@gmail.com`.

## Email activation (required)
FormSubmit requires the recipient to confirm the first activation email before it will deliver submissions. After deploying the site, submit one test order using your own email, then open `khbtbtaa@gmail.com` and click the activation/confirmation link sent by FormSubmit. Check Spam if it does not appear. After activation, submit another test order and verify it arrives.

## Deploy on Vercel
1. Import this GitHub repository into Vercel.
2. Keep the default settings (static site; no build command required).
3. Deploy. The `index.html` file is served at the root.

## Notes
- The form sends the customer email, WhatsApp number, and selected plan to the configured inbox.
- Do not put passwords, payment card details, or other sensitive information in the form.
- Update the FormSubmit recipient in `index.html` if the inbox changes.
