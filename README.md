# i3 for PSA members

A static page. Open `index.html` in a browser to preview it.

- **Uploading:** upload everything in this folder, including `assets`. It can be its own repository or a `psa` folder inside an existing one.
- **Before launch:** in `index.html`, delete the line `<meta name="robots" content="noindex, nofollow">`, then set a canonical URL and a full `og:image` address.
- **Form:** put the HubSpot form ID in `CONFIG.hubspot.contactFormGuid` in `index.html`. While it is empty, the form shows a prototype message and sends nothing. It uses the fields `firstname`, `email`, `company` and `i3_channel_request`. The readiness check in `survey.html` has its own `formGuid`.
- **Content lists:** `LOGOS`, `VIDEOS` and `ALERTS` are near the top of the script in `index.html`.
- **Legal pages:** English and French, made from `legal.json`. The wording needs approval from a lawyer before launch, and the French from a French-speaking lawyer or certified translator.
- **Motion:** GSAP 3.13 from cdnjs. The page is complete without it and with reduced motion turned on.
