# RobMcLeod.com

A single-page, static "headquarters" for Rob McLeod and his four brands. It is plain HTML, CSS and a small vanilla JavaScript file. There is no build step, framework, CMS or database.

```
robmcleod.com/
├── index.html          the whole site
├── styles.css          all styles; colour and type tokens at the top
├── script.js           mobile menu, copy-email button, scroll reveals (optional)
├── favicon.svg
├── robots.txt
├── sitemap.xml
└── assets/
    ├── images/         photos, screenshot, illustration, social image
    └── logos/          the four brand logos
```

The page works with JavaScript turned off. If JavaScript is off, the menu stays visible, every section shows immediately and the email address can still be selected and copied.

---

## 1. Deploying on Plesk

1. In Plesk, open **Websites & Domains → robmcleod.com → File Manager**. The document root is usually `httpdocs/`.
2. Upload the **contents** of this folder into `httpdocs/`: `index.html`, `styles.css`, `script.js`, `favicon.svg`, `robots.txt`, `sitemap.xml` and the `assets/` folder. Don't upload the folder itself.
3. Delete any default `index.html` or `index.php` that Plesk placed there, if it differs.
4. Under **SSL/TLS Certificates**, issue a free Let's Encrypt certificate. Then turn on **Permanent SEO-safe 301 redirect from HTTP to HTTPS**.
5. Under **Hosting Settings**, choose the preferred domain **robmcleod.com** (without www) so it matches the canonical URL.
6. Visit https://robmcleod.com/ and check the page.

To update the site later, re-upload only the files that changed.

Optional: you can submit `https://robmcleod.com/sitemap.xml` in Google Search Console.

---

## 2. Replacing the placeholders

Every placeholder is a clearly labelled SVG file. To swap one in:

1. Export your image at (or above) the size listed below, in the same proportions.
2. Put it in the same folder, for example `assets/images/hero-rob.jpg`.
3. In `index.html`, change the `src` from `.svg` to the new file name.
4. Update the `alt` text so it describes the real image.
5. Keep the `width`/`height` attributes as the listed proportions. They prevent the layout from shifting while images load.

Aim for JPG or WebP files under about 300 KB each (use squoosh.app or similar). Photos are cropped with `object-fit: cover`. The Adventures illustration is never cropped.

### Asset inventory

| File | Size / ratio | What's needed |
|---|---|---|
| `images/hero-rob` | 1200×1500 (4:5 portrait) | **The key image.** Rob in motion: mid-throw, a record attempt or an action moment outdoors. Authentic, confident, curious. Keep the upper-left corner fairly clear, because a small red disc graphic overlaps it. |
| `images/wrm-keynote` | 1200×1500 (4:5) | Rob on stage, mid-keynote, or a world record attempt in progress. Darker or moody images suit the midnight section. |
| `images/frisbeerob-assembly` | 1600×1200 (4:3) | A school assembly: Rob performing, a gym full of students. Energetic and joyful. |
| `images/frisbeerob-workshop` | 900×900 (1:1) | A close-up of students learning to throw or catch. Check photo permissions for children's faces. |
| `images/playbook-screenshot` | 1600×1000 (16:10) | **A real screenshot** of FrisbeePlaybook.com, such as the game library or a game page. It appears inside a browser frame. |
| `images/adventures-illustration` | 1800×1013 (16:9 landscape) | **Published artwork** of young Rob exploring with his red Frisbee. Shown uncropped at its original proportions. If your artwork isn't 16:9, update `width`, `height` and the `aspect-ratio` in `.adv-figure img`. |
| `images/experiences-panorama` | 2400×1000 (12:5 wide) | A wide shot of a crowd, a community event or a mass record attempt. The bottom fades into charcoal, so keep the subject in the upper two-thirds. |
| `images/og-image.png` | 1200×630 | The social sharing image. A concept is included (`og-image.svg`). Put a photo of Rob in the right-hand panel and re-export it as a PNG or JPG. |
| `logos/world-record-mindset` | about 260×72, SVG preferred | **Light / reversed** version, because it sits on midnight. |
| `logos/frisbee-rob` | about 260×72 | Full-colour version for a light peach background. |
| `logos/frisbee-playbook` | about 260×72 | Full-colour version for a light green background. |
| `logos/adventures-with-frisbee-rob` | about 300×72 | Full-colour version for a parchment background. Use it exactly as designed. |

Logos are shown 44px tall (36px on phones), with their width set automatically. Horizontal lockups work best.

---

## 3. Creative decisions

- **A magazine about a life's work.** The hero works like a cover, with an oversized headline, a single portrait and a "Fig. 01" caption. The brands section opens with a **contents page** (01 to 04), and each brand is then a full-width **chapter**. The contents page also answers "how does this fit together?" at a glance, before anyone scrolls.
- **Neutral parent, distinctive children.** The parent brand uses only charcoal, warm white and one red dot. The four chapters are the only places strong colour appears, so each brand keeps its own personality:
  - *World Record Mindset*: midnight background, a gold "personal-best" step line, a faint outlined "PB" and a Record Red button. Bold and premium.
  - *Frisbee Rob*: warm peach, a tilted photo collage, a flying disc and rounded corners. Energetic and joyful.
  - *Frisbee Playbook*: a subtle playing-field grid with a centre-circle marking, an uppercase athletic headline and the real product in a browser frame. Practical, not a dashboard.
  - *Adventures*: parchment, a storybook serif italic headline and the illustration mounted like a print. Warm and timeless.
- **Flight paths, not sports graphics.** Dotted trajectory lines cross the hero, the photo placeholders and the contact section. Flight is the only recurring motif.
- **Typography.** Sora (headings) and Inter (body), with **Instrument Serif italic** for a few accent words: *Capable*, *Extraordinary* and the Adventures headline. This gives the page an editorial, human voice without a third heavy typeface.
- **Credentials as a quiet strip.** The numbers are large and static, with no counters. Gold "+" signs tie them to achievement.
- **Experiences stays open-ended.** A panorama fades into charcoal, and the opportunities are a numbered list that ends with an added line, *"Something nobody has tried yet"*. This signals collaboration rather than a fixed menu of services. Delete that `<li class="exp-blank">` if you prefer the list exactly as briefed.
- **Contact is the email address.** It is large, underlined in Record Red, selectable with one click and has a Copy button. There is no form to maintain.
- **Buttons** share one shape (52px pill, Sora 600) and change only colour per brand. Every combination meets WCAG AA (see section 4).
- **Motion is restrained.** The hero flight line draws in, the disc spins into place and sections fade up gently. All of it is turned off under `prefers-reduced-motion`, and nothing is hidden if scripts or animations fail.
- **"About" in the navigation** goes to the credentials strip directly below the hero intro. A separate biography section was deliberately left out.

---

## 4. Items that need confirmation

| Item | Current value | Status |
|---|---|---|
| Frisbee Rob primary colour | `#C8431B` "disc orange" (buttons, accents) | **Provisional.** FrisbeeRob.com couldn't be inspected during the build. Replace `--fr-primary` and `--fr-primary-hover` in `styles.css`. |
| Frisbee Playbook primary colour | `#1D7A4B` "field green" | **Provisional.** FrisbeePlaybook.com couldn't be inspected. Replace `--fp-primary`, `--fp-primary-hover` and the green `rgba(29, 122, 75, …)` values in `.brand--fp`. Match its typography too, if it uses a distinctive font. |
| Adventures supporting colours | Parchment `#F7F1E5`, gold `#D9AA49` | Proposed in the brief. Navy `#12305A` is established. |
| Parent palette | Charcoal `#171C24`, warm white `#F7F5F0`, secondary text `#5D6776` | Secondary text was darkened from `#657080` to `#5D6776` for stronger AA contrast. |
| Statistics | 14 Guinness, 21 WFDF, 14 World Championships, 700+ schools, 300,000+ students, 8,500+ workshops | As supplied. Check them before launch. |
| Email | info@robmcleod.com | Make sure this mailbox exists and is monitored. |
| Social media | None included | No verified URLs were supplied. To add them, put links in the footer and a `"sameAs": [...]` list in the Person structured data in `index.html`. |
| Brand URLs | worldrecordmindset.ca, frisbeerob.com, frisbeeplaybook.com, adventureswithfrisbeerob.com | Confirm each one loads over HTTPS. |
| Structured data | Person plus four Organizations with Rob as founder | Confirm "founder" is accurate for each brand. |

When you have a confirmed colour, check its contrast against white text at webaim.org/resources/contrastchecker. Button text needs **4.5:1**.

Measured contrast for the current buttons (white text): Record Red 4.64 · Frisbee Rob (provisional) 4.91 · Playbook (provisional) 5.33 · Adventure Navy 13.16.

---

## 5. Fonts

Fonts load from Google Fonts (Sora, Inter and Instrument Serif). To self-host them instead, for privacy or offline reliability, download the WOFF2 files into `assets/fonts/`. Then replace the Google Fonts `<link>` in `index.html` with `@font-face` rules at the top of `styles.css`. The site falls back gracefully to system fonts.
