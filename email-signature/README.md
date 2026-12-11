# Sprocket email signature

The standard signature for everyone at Sprocket: the coral symbol, a divider, your name, title and contact details, and the disclaimer.

![Signature on light and dark backgrounds](preview.png)

## Files

| File | What it is |
|---|---|
| `sprocket-email-signature.html` | The signature template. Tables and inline styles only, so it renders in Outlook, Gmail and Apple Mail. |
| `../site/assets/email/sprocket-symbol-coral@2x.png` | The symbol used in the signature, 80×81 px on a transparent background, shown at 40×41 px. Served from `https://sprocket.financial/assets/email/`. |
| `../site/assets/email/sprocket-symbol-coral@3x.png` | The same symbol at 120×122 px, for very high-density screens. |
| `../site/assets/email/sprocket-logo-color@2x.png`, `sprocket-logo-reversed@2x.png` | Full logos on transparent backgrounds (296×60 px) for other email uses: color on light grounds, reversed on dark. |

All images have transparent backgrounds. The signature's text has no fixed color, so it takes your mail app's text color and flips with light and dark mode. Only the links (indigo, `#5B5BF0`) and the divider (`#8A93A6`) have fixed colors, chosen to read on both.

## Set it up

1. Open `sprocket-email-signature.html` in a text editor and replace the four bracketed fields: `[Full Name]`, `[Title]`, `[+1 (000) 000-0000]` (also update the number in `tel:+10000000000`) and `[name]` (twice, in the email link).
2. Open the saved file in a web browser, select everything on the page (Ctrl+A or Cmd+A) and copy it.
3. Paste it into your mail app:
   - **Gmail:** Settings › See all settings › General › Signature › Create new, paste, then Save changes at the bottom.
   - **Outlook (new Outlook and Outlook on the web):** Settings › Accounts › Signatures › New signature, paste, Save.
   - **Outlook (classic desktop):** File › Options › Mail › Signatures › New, paste into the editor, OK.
   - **Apple Mail:** Settings › Signatures › add (+), paste, and untick "Always match my default message font".
4. Send yourself a test email and check it in light and dark mode.

## Rules

- Don't change colors, add images or banners, or add a quote or sign-off line to the signature itself.
- Keep the disclaimer, word for word: "Sprocket is not a bank. Sprocket is a payment services integrator and operator serving banks and licensed financial institutions." It matches the website's current disclaimer; update both together if it changes.
- Fonts fall back to Arial in most mail apps; that's expected.
- The line motif is for presentations only and never goes in a signature.
