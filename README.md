# Taha Pourhassani — Personal Website

React + Vite + Tailwind CSS. Personal portfolio, About and Resume.

## Open the local preview

On this Mac, double-click `start.command`. Keep its Terminal window open while viewing the website. Press Control+C in that window to stop it.

The project-local Node.js runtime lives in the workspace's `.tools` directory, outside this repository. Nothing is installed system-wide.

With Node.js 24 installed elsewhere:

```sh
npm ci
npm run dev
```

## Build

```sh
npm run build
npm run preview
```

## Current milestone

Portfolio order: portrait introduction, Background, visible Engineering Projects, Education & Skills (including individual language rows), Experience & Leadership, Creative Projects & Productions, Connect. Technical work order: timetable automation, networking (RTT and proxy), warehouse management, AVR. NLP has its description in Engineering Projects and a presentation-only card as the fourth item in the lower Projects & Productions gallery. No description or role paragraph is repeated below that presentation card. CV remains unchanged.

Both CV buttons use the stable URL `/resume/Taha-Pourhassani-CV.pdf`. The candidate PDF is copied unchanged from the latest one-page, photo-free English CV with dark emerald headings. Its SHA-256 is `8d60dc8caac07e61805f677ecdcdebfb1f6d85053a1bc4ada11489b6ccb64897`. Do not regenerate it from older CV scripts or Word drafts. The user must approve this preview before publication.

Build with `npm run build`. GitHub Actions builds and deploys `dist` to GitHub Pages on pushes to `main`. Live address: https://tahapourhassani.github.io/.

## Validation

Production build and desktop/tablet/mobile checks cover widths 1440, 1024, 768, 390 and 320: content order, image loading, horizontal overflow, navigation and eight social links. Both downloaded PDFs must match the source file byte-for-byte. Check the research presentation from its technical card and media cover, all four slides, three playable videos, dialog closing, and keyboard skip navigation.

## Public content boundaries

Only website files and approved public portfolio media belong in this repository. NLP and computer-vision project source code, the full research deck, credentials and private client materials must stay outside it. The website's own browser-delivered HTML/CSS/JavaScript is public when deployed.

NLP credit: research review and presentation of the Microsoft/Miroculus case study, not original implementation or benchmark results. Automotive credit: AI-assisted opening arc and most zoom movements, not original filming or final editing. YANI credit: concept, AI image/video generation and editing.
