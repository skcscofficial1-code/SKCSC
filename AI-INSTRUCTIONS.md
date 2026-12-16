# Instructions for the AI receiving these files

You are continuing work on the website of **Shahid Kamaruzzaman College Science Club (SKCSC)**: one static HTML page (`index.html`, about 470 KB), no framework, no build step. The user writes in Bengali (sometimes mixed with English), so reply in Bengali. The site is hosted on GitHub Pages from the repository root.

## What is in this zip, and what is not
Included: `index.html` (the whole site: HTML, CSS, JS), `images/`, `fonts/`.
Left out on purpose to keep the zip small (they already live in the user's GitHub repo): `videos/` (clip1..9.mp4 for the hero loop, physics/chemistry/biology/math.mp4 for the department panels), `files/` (research PDFs and their page images). Without them the page still opens: video areas show their poster image and the research page images are missing. Do not delete or rename any of these paths in `index.html`, the repo expects them:
```
videos/clip1..clip9.mp4, videos/physics|chemistry|biology|math.mp4
files/SKCSC_Python_in_AI.pdf, files/python-ai/p-1..6.jpg
files/SKCSC_Antimatter.pdf,   files/antimatter/p-1..6.jpg
files/SKCSC_Black_Hole.pdf,   files/blackhole/p-1..7.jpg
```
Some fonts (Sohid Osman Hadi, FN Mahin Dui Dashok, SutonnyOMJ) are licensed fonts: do not upload or share them anywhere else.

## How to work
1. Edit `index.html` only (add new files only when really needed).
2. After every change, send the user the complete updated `index.html` (and any new asset files). The user copies them into the GitHub repo. Do not send the videos back.
3. Keep Bengali text and the existing design as they are unless asked. Do not redesign.

## Page map (all in index.html)
- `nav` (sticky, black): brand, **Our Community** (hover/tap dropdown: "Our Members" -> `#about-members`, "Join Us on Instagram & WhatsApp" -> `#about-join`), **Departments** dropdown (Physics, Chemistry, Biology, Math; Physics expands to Research Papers: Centrifugal Rounds Related, Antimatter, Black Hole), News, **Research & Files** dropdown (the same 3 papers plus Python in Artificial Intelligence), Join Us, college logo link.
- `header.hero#hero`: two crossfading background videos (`clips[]` in the script), title, tagline (fade-in), green "Join as a Volunteer" button, college badge.
- `section#motto`: motto and banner.
- `section#departments.story`: four panels in a horizontal swipe scroller with "পরবর্তী বিষয়" / "পূর্ববর্তী বিষয়" buttons. Each has a "বিস্তারিত" button to `#details-physics|chemistry|biology|math`.
- `section#join`: "স্থায়ী সদস্য হওয়ার ৫ ধাপ" on white, numbered rows left, round campus photo right.
- `section#news` (class `feature event`, English): "Featured Event", 14 December 2026 official launch text plus two photos (`images/event-launch-1.jpg`, `images/event-launch-2.jpg`). No "বিস্তারিত" button (user asked to remove it). `section#about` (English): eyebrow "About", h2 "Our Community", h3 "Our Information" with a short intro line, then Our Members and Join Us. No "বিস্তারিত" button either. The old `#details-news` / `#details-about` sub-pages are still in the file but nothing links to them.
- `section#apply`: application info and the form. It posts with `fetch` to `https://formsubmit.co/ajax/skcscofficial1@gmail.com` (`APPLY_ENDPOINT` in the script).
- Sub-pages, shown one at a time by a small hash router at the bottom of the script (class `subpage`, `body.detail-view`):
  - `#details-physics`: "Research Papers" with 3 option cards. Clicking one opens that paper below (`#paper-centrifugal`, `#paper-antimatter`, `#paper-blackhole`; these hashes also work as direct links and open the Physics page with that paper). To add a paper: add a `.paper-opt` button, a `.paper` block, and a dropdown link.
    - Centrifugal is an embedded HTML page in an `iframe srcdoc`. Antimatter and Black Hole are PDF page images with a Contribution box (Abdur Rahman, Ahnaf Shad) and a PDF download button.
  - `#research-python`: Python in Artificial Intelligence (page images, Contribution: Rahul, PDF download).
  - `#details-chemistry|biology|math|news|about|research`: "Oops! It's in development." placeholders. In the Departments dropdown, the three Physics sub-items (Centrifugal Rounds Related, Antimatter, Black Hole) all link to `#details-research` (Oops page) for now; the Research & Files dropdown and the Physics page cards still open the real papers.

## Decisions the user already made (keep them)
- English text uses the original fonts (Inter / Public Sans). The decorative Hello Christmas font was rejected.
- No scroll-jacking. Departments are a horizontal carousel with side buttons at the bottom corners.
- Buttons: "Join as a Volunteer" green-to-teal gradient; "আবেদন করো"/apply buttons black and white where specified.
- All sections share one left/right edge (`--gx`), headings follow the same pattern (small orange label, then h2).
- Layout inspiration: science.nasa.gov/eyes.

## Waiting for content from the user
"কমিউনিটি" (Our Community) updates (user will describe them), the "বিস্তারিত" pages of Chemistry, Biology, Math, News and About, the Google Form link on the join button, featured event, about text, researcher photo for the Centrifugal paper.
- Departments dropdown: the Physics "Research Papers" list is always open inside the menu (`.dd-menu .sub{display:block}`). It used to open only while Physics was hovered, which changed the menu height and made the menu close when the pointer moved down to Chemistry/Biology/Math. Do not make it hover-dependent again.
- `section#about` (Our Community) now also lists the club's members (`.members`, `.m-card`): name, member ID (SKCSC-M-001...), role, plus Preferred Academic Department, Preferred Club Track and Verifiable Skills (`.m-f`). Committee Members are shown first in their own group (`h4.m-grp` + `ul.m-grid`), General Members after them in a second group. A new member goes into the group matching their role; empty fields show "—". The source is the Google Sheet "SKCSC Recruited Members Database (2026-2027)". Left out on purpose (Past Experience and Statement of Purpose too): phone/WhatsApp, guardian contact, email, address, blood group, college roll, fund status (members are students, many under 18). To add a member, copy one `<li class="m-card">`. Phone numbers only after every member agrees.

## Standing rule from the user (do this every time)
After EVERY update to the website, also prepare a fresh `AI-INSTRUCTIONS.md` for the next AI: current state, what changed in this update, decisions to keep, content still awaited, and this rule itself. Send it together with the complete updated `index.html`.

- `section#about` ends with a "Join Us" block (`.m-join`): Instagram button (currently the post link https://www.instagram.com/p/Dg9i0SzGgk5/, tracking params removed; the user may want the profile link instead) and a disabled WhatsApp button. WAITING: the user's WhatsApp link (group invite or wa.me). When it arrives, replace the `<span class="m-join-btn wa off">` with `<a class="m-join-btn wa" href="..." target="_blank" rel="noopener">WhatsApp</a>`.

- Decision: the headings of the Featured Event and Our Community sections are in English (user request). Keep the user-facing English text of these two sections in English.

## Change log
- 2026-12-16 (update 2): member cards got Preferred Academic Department, Preferred Club Track, Verifiable Skills (from the Google Sheet export). Committee members now listed first, general members after. The standalone `index.html` uploaded next to the zip was an older version without member cards; the zip version is the base.
- 2026-12-16 (update 3): added the Join Us (Instagram + WhatsApp) block after Our Members; WhatsApp link still missing.
- 2026-12-16 (update 4): Featured Event filled (launch on 14 Dec 2026, two photos; new files `images/event-launch-1.jpg` and `images/event-launch-2.jpg` must be copied into the repo's `images/` folder). "আমাদের পরিচিতি" became "Our Community" with an "Our Information" subheading; "বিস্তারিত" buttons removed from news and about. Nav "Our Community" now has a dropdown (Our Members, Join Us on Instagram & WhatsApp) with ids `#about-members` and `#about-join`. WhatsApp link is still missing.
