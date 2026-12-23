# SHIMSPANTRY Website

Responsive one-page website for a beauty and wellness brand partner: brand launch, vendor and distribution coordination, influencer marketing, and product planning and manufacturing.

## Content

See [CONTENT-PLAN.md](CONTENT-PLAN.md) for the page structure and wording assumptions.

## Local preview

```bash
python3 -m http.server 4173 --directory .
```

Open `http://localhost:4173`. The repository's existing `assets/` directory must be present.

## Inquiry delivery

The contact form submits directly to FormSubmit using HTTPS POST and delivers inquiries to kate@shimspantry.com. It works without JavaScript. FormSubmit's default spam protection stays enabled; its confirmation page handles the result.

Before launch:
1. Deploy this branch to the intended site URL.
2. Submit a clearly labeled test inquiry from that URL.
3. Open the FormSubmit activation email in kate@shimspantry.com and confirm the destination (check spam).
4. Submit another test inquiry and verify that all selected services and the message arrive. Verify that replying targets the visitor's email.

Delivery has not been verified in the recipient inbox. Do not assume the first activation submission was delivered; send a fresh test after activation. Deployment to the production domain is managed separately.

Reference: https://formsubmit.co/
