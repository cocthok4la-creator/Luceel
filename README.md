<div align="center">

# Luceel

**Free, private web tools that run entirely in your browser.**

No account. No watermark. No upload. Your files never leave your device.

[**luceel.in**](https://luceel.in) · [Report a bug](https://github.com/cocthok4la-creator/Luceel/issues) · [Request a feature](https://github.com/cocthok4la-creator/Luceel/issues)

</div>

---

## What is Luceel?

Luceel is a small family of single-purpose web tools. Everything is calculated, drawn and exported inside your browser tab, so the details you type and the files you choose are never sent to a server.

## The tools

| Tool | What it does |
| --- | --- |
| **Luceel Resume** | Resume builder with one master profile and a tailored version per job. Job match, honest writing coach, ATS text view, six-second recruiter view, one-page fit, regional formats (US, UK, Germany, India), six languages with right-to-left layout, QR code, share link and a job tracker. Exports PDF, Word, plain text and JSON. |
| **Luceel Mark** | QR code and barcode generator with a scan check, plus extra QR tools. |
| **Luceel Size** | Shrink a photo or PDF to the exact file size a form asks for. Photo to size, images to PDF, PDF to size, merge and split PDF, photo checker, batch resize, signature cleaner, passport sheet, document scanner and more. |
| **Luceel Student** | Study helpers such as flashcards. |
| **Luceel Calc** | Simple money calculators for planning. Results are estimates. |
| **Luceel Business** | Visiting cards, menus, product labels and coupon codes for small businesses. |
| **Luceel Play** | Small browser games. Scores stay in your browser. |
| **Luceel Utility** | Password maker, text case, JSON formatter, Base64, colours from an image, Markdown to PDF and a spin wheel. |

## Privacy by design

- No sign-up, no backend and no database. The site is static files.
- Your work is saved in your browser's local storage only. Clearing browser data removes it.
- Share links keep the resume inside the part of the URL after `#`, which browsers do not send to servers.
- The only third-party service for data is Google Analytics for anonymous visit counts.

## Tech

- A single `index.html` with its own CSS and JavaScript. No build step and no framework.
- Libraries are loaded unchanged from cdnjs, and only when a tool needs them: [pdf-lib](https://github.com/Hopding/pdf-lib), [PDF.js](https://github.com/mozilla/pdf.js), [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator), [jsQR](https://github.com/cozmo/jsQR) and [heic2any](https://github.com/alexcorvi/heic2any).
- Fonts: Bricolage Grotesque, Hanken Grotesk and Newsreader (SIL Open Font License 1.1).
- Hosted on Cloudflare Workers with static assets.


Found a vulnerability? Please open an issue without exploit details, or contact the maintainer privately through the links on [luceel.in](https://luceel.in).


## Support and feedback

Open an [issue](https://github.com/cocthok4la-creator/Luceel/issues) and tell us what you were doing and what you saw on screen. You can also follow [@luceelofficial](https://x.com/luceelofficial) on X, [YouTube](https://www.youtube.com/@luceelofficial), [Pinterest](https://in.pinterest.com/luceelofficial/) and [Reddit](https://www.reddit.com/user/luceelofficial/).

## Licence

Third-party libraries and fonts keep their own licences, listed on the site's [Licences](https://luceel.in/licences) page. The Luceel names, logos and icons were made for this project.

QR Code is a registered trademark of DENSO WAVE INCORPORATED. Other product names are trademarks of their owners and are used only to describe what a tool works with. Luceel is not affiliated with or endorsed by them.
