# Study Flair · term pass

Upload the **study-flair** folder to your website (it needs https, e.g. Netlify, GitHub Pages, Cloudflare Pages). Nothing else to set up.

## Giving a learner their code
1. The learner pays KES 100 to 0757364644, then taps **Send proof on WhatsApp** in the app. You get their message with their device ID.
2. Check the money reached your M-PESA.
3. Open `yourwebsite/owner.html`, enter your password, paste their message, tap **Make code**.
4. Tap **Reply on WhatsApp** (or **Copy code**). The learner pastes it into the app and taps **Activate**.

A code works only on that learner's device and stops working at the end of the term (plus 7 days).

## Your own copy (free, unlimited)
On `owner.html`, tap **Unlock this device as owner**. That phone or computer then has every feature with no payment and no expiry. Repeat on each device you use. Open `owner.html` from the same website address as the app.

## Two things to do
- **Change the password.** The first password was given to you in the chat. On `owner.html`, use *Change password*, then upload the downloaded file over the old one.
- **Check the term dates.** `owner.html` has a TERMS list near the top of its script (2027 dates are placeholders). Replace them with the official calendar, and add next year's before it is needed. Free limits and the price are in `config.js`.

## Good to know
- Keep `owner.html` private: don't share its link. The password protects it, so choose a long one.
- Don't edit `publicKey` in `config.js`; every code would stop working.
- If you ever change an app file, raise `VERSION` in `sw.js` so installed phones refresh.
- Free-version limits are kept on the learner's device, so someone determined can reset them by clearing site data. They cannot make a code.
