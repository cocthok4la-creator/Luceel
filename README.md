<div align="center">

# Luceel

**Free, private web tools that run in your browser.**

No account. No watermark. Your files are never uploaded.

[**luceel.in**](https://luceel.in) · [Report a bug](https://github.com/cocthok4la-creator/Luceel/issues) · [Request a feature](https://github.com/cocthok4la-creator/Luceel/issues)

</div>

---

## What is Luceel?

Luceel is a small family of single-purpose web tools. Your resumes, QR codes, photos and PDFs are processed inside your browser tab and are never uploaded. The one exception to local processing is the Luceel AI chat, which sends your question to an AI service.

## The tools

| Tool | What it does |
| --- | --- |
| **Luceel Resume** | Resume builder with one master profile and a tailored version per job. Includes job match, a writing coach, ATS text view, six-second recruiter view, one-page fit, regional formats (US, UK, Germany, India), six languages with right-to-left layout, QR code, share link and job tracker. Exports PDF, Word, plain text and JSON. |
| **Luceel Mark** | QR code and barcode generator with a scanner and extra QR tools. |
| **Luceel Size** | Make a photo or PDF fit the file size a form asks for. Includes images to PDF, merge and split PDF, and photo and document tools. |
| **Luceel Student** | Attendance, citations, exam planner, flashcards and notes to PDF. |
| **Luceel Calc** | SIP, loan EMI, HRA and GST calculators, plus a bill splitter. Results are estimates. |
| **Luceel Business** | Visiting cards, menus, product labels and coupon codes for small businesses. |
| **Luceel Play** | Small browser games. Scores stay in your browser. |
| **Luceel Utility** | Password maker, text case, JSON formatter, Base64, colours from an image, Markdown to PDF and a spin wheel. |
| **Luceel AI** | Chat that answers questions about Luceel and its tools. |

## Privacy

- No sign-up and no accounts.
- Your saved work stays in your browser's local storage. Clearing browser data removes it.
- Share links keep the resume inside the part of the URL after `#`, which browsers do not send to servers. Anyone with the link can read it.
- **AI chat:** your question and matching site text are sent to Cloudflare Workers AI. Do not type personal details.
- **Likes:** the tool you liked is stored under a scrambled random code, with no name or email.
- **Analytics:** Google Analytics and Cloudflare Web Analytics count visits.
- **Ads:** Google AdSense shows ads and can use cookies and your IP address.
- Fonts load from Google Fonts, and some tools load code libraries from cdnjs.

## Tech

- A single `index.html` with its own CSS and JavaScript. No build step and no framework.
- Libraries are loaded unchanged from cdnjs, only when a tool needs them: [pdf-lib](https://github.com/Hopding/pdf-lib), [PDF.js](https://github.com/mozilla/pdf.js), [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator), [jsQR](https://github.com/cozmo/jsQR) and [heic2any](https://github.com/alexcorvi/heic2any).
- Fonts: Poppins, Bricolage Grotesque, Hanken Grotesk and Newsreader (SIL Open Font License 1.1).
- Hosted on Cloudflare Workers with static assets.

## Security

Found a vulnerability? Please open an issue without exploit details, or contact the maintainer privately through the links on [luceel.in](https://luceel.in).

## Support and feedback

Open an [issue](https://github.com/cocthok4la-creator/Luceel/issues) and tell us what you were doing and what you saw on screen. You can also follow Luceel on [X](https://x.com/luceelofficial), [YouTube](https://www.youtube.com/@luceelofficial), [Pinterest](https://in.pinterest.com/luceelofficial/) and [Reddit](https://www.reddit.com/user/luceelofficial/).

## Licence

Third-party libraries and fonts keep their own licences, listed on the site's [Licences](https://luceel.in/licences) page. The Luceel names, logos and icons were made for this project.

QR Code is a registered trademark of DENSO WAVE INCORPORATED. Other product names are trademarks of their owners and are used only to describe what a tool works with. Luceel is not affiliated with or endorsed by them.
