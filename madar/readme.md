# Madar | Final Project (HTML + CSS)

Static, Arabic (RTL) front-end project: five main pages and two helper pages inside nested iframes. No JavaScript, no CSS libraries.

## 1. How to open

1. Clone the repository (branch `project-final`) or unzip it into a new folder.
2. Open the folder in VS Code and run **Live Server** on `index.html`.
3. All paths are relative, so the project works from any folder.

## 2. File map

```
madar/
├── index.html
├── courses.html
├── course.html
├── schedule.html
├── contact.html
├── README.md
├── css/
│   ├── shared.css          (variables, reset, layout, components, header, footer, media queries)
│   ├── index.css
│   ├── courses.css
│   ├── course.css
│   ├── schedule.css
│   ├── contact.css
│   ├── preview.css
│   └── session-card.css
├── widgets/
│   ├── preview.html        (iframe inside course.html)
│   └── session-card.html   (iframe inside preview.html)
├── assets/
│   └── guide.pdf           (download file: replace with the real file name)
└── screenshots/
```

Pages in `widgets/` load CSS and link to pages with `../`.

## 3. Shared components

| Component | Defined in | Used by |
|---|---|---|
| `:root` variables, reset, body, headings | shared.css | all pages |
| `.container`, `.section` | shared.css | all main pages |
| `.header-site`, `.logo`, `nav` | shared.css | 5 main pages |
| `.footer-site`, `.footer-grid`, `.footer-bottom` | shared.css | 5 main pages |
| `.btn`, `.primary-btn`, `.secondary-btn`, `.btn-group` | shared.css | all main pages |
| `.card`, `.card-course`, `.card-title` | shared.css | index, courses, course, schedule, contact |
| `.badge`, `.badge-warm`, `.muted-text` | shared.css | all pages |
| `.grid-3` | shared.css | index, courses |
| `.cta-strip` | shared.css | index, courses, schedule, contact |
| `.help-link` (fixed) | shared.css | 5 main pages |
| `.page-intro` | shared.css | courses, schedule, contact |

Page files hold only what is specific to the page (hero, skills grid, schedule box, summary card, stacked alerts, ...).

## 4. Grid decisions

| Where | Grid | Why |
|---|---|---|
| Home hero | `1.05fr 1fr`, gap 48, `align-items: center` | text and dark panel side by side; one column under 1024px |
| Course cards | `.grid-3`: 3 columns, 2 on tablet, 1 on mobile | equal cards; cards stretch to the row height |
| Skills panel | `repeat(3, 180px)` x `repeat(2, 64px)`, gap 24 | fixed tracks so the free space is visible (see section 5) |
| Course page | `minmax(0, 1fr) 320px`, gap 32, `align-items: start` | content + sticky summary card; `start` is needed for sticky |
| Schedule page | `1fr 320px`, gap 32 | meetings box + reminder card |
| Meeting row | `88px 1fr` (68px on mobile) | day/time column + details |
| Contact and FAQ | `repeat(2, 1fr)`, gap 24 (1 column, gap 16 on mobile) | equal cards |
| Footer | `2fr 1fr 1fr`, gap 32 (1 column on mobile) | brand + two link lists |

## 5. Alignment (skills panel)

- **Items inside their cells:** `justify-items: center; align-items: center` on `.skill-grid`. Every skill card is centered in its cell.
- **Track group inside the container:** `justify-content: center; align-content: center`. The whole group of tracks is centered inside the panel.
- **One item only:** `.devtools { justify-self: start; align-self: end; }`. DevTools sits at the start of its cell horizontally and at the bottom vertically.

**Free space at 1440px**

- Panel width 1120 - 2 (border) - 48 (padding) = **1070px** inner width.
- Tracks: 3 x 180 + 2 x 24 = **588px**.
- Free horizontal space: 1070 - 588 = **482px**, so `justify-content: center` visibly moves the group (about 241px on each side).
- Vertical: panel height 280 - 2 - 48 = 230px inner; rows 2 x 64 + 24 = 152px; free space = **78px**, so `align-content: center` works.
- If the columns used the whole width, there would be no free space and `justify-content` would have no visible effect. The same is true vertically: it needs extra height.

## 6. Link test results

Tested through Live Server, from more than one page.

| Link | Expected | Result |
|---|---|---|
| Logo (all pages) | index.html, same tab | |
| Nav: الرئيسية / الدورات / تفاصيل الدورة / البرنامج / تواصل معنا | the matching page, active state updates | |
| Home: اكتشف الدورات / شاهد البرنامج | courses.html / schedule.html | |
| Home: عرض جميع الدورات | courses.html | |
| WEB card button | course.html | |
| Other 5 card buttons | contact.html | |
| ساعدني أختار | contact.html | |
| شاهد المواعيد | schedule.html#week-1 | |
| تفاصيل المسار (6 rows) | course.html | |
| خطة الدورة / footer خطة التعلّم | course.html#syllabus (also from another page) | |
| Pill links | courses.html#foundations / #practice | |
| تحميل دليل الدورة | assets/guide.pdf downloads | |
| Email / phone | mailto: / tel: | |
| Footer الأسئلة المتكررة | contact.html#faq | |
| Help link (fixed) | contact.html from every page | |
| Breadcrumb | index.html, courses.html | |
| External MDN links | open in a new tab | |

Fill the Result column with Pass / Fail and a note.

## 7. Iframe target experiments

Each test started from a fresh load of `course.html`.

| Link | `target` | Which frame changed? | Did the main page title change? | What stayed visible? |
|---|---|---|---|---|
| داخل الإطار | `_self` | only the inner frame (courses.html loads inside it) | No | the preview frame and the course page |
| داخل المعاينة | `_parent` | the preview frame (schedule.html loads in it) | No | the course page around the preview |
| في الصفحة كاملة | `_top` | the whole browser page | Yes (contact page title) | nothing from the course page |

Screenshots: `target-self.png`, `target-parent.png`, `target-top.png`.

## 8. noopener vs noreferrer

Both external links use `target="_blank"`.

- `rel="noopener"`: the new page gets `window.opener = null`, so it cannot control or navigate the page that opened it. It does **not** stop the Referer header from being sent. Modern browsers already apply this behaviour to `_blank`, but writing it makes the intent explicit.
- `rel="noreferrer"`: stops the Referer information from being sent **and** also gives the opener protection.

Tested with Live Server (not `file://`, where the referrer is empty anyway and proves nothing).

Result of my test: (write what you saw, e.g. `document.referrer` on the destination page).

## 9. sticky vs fixed

- **sticky**: the course summary card (`top: 24px`, desktop only) and the meetings box header (`top: 0` inside its scroll box). The element stays in the normal flow and sticks only while its container is in view. It needs `align-items: start` on the grid and no `overflow: hidden` on ancestors.
- **fixed**: the round help link (bottom 20px, `inset-inline-end: 20px`, `z-index: 10`). It is removed from the flow and stays at the window edge. The footer has 96px of bottom padding so the last text is not covered.
- **absolute**: the two stacked alerts on the contact page and the floating badge on the home dark panel, positioned inside a `position: relative` parent. `z-index` only sets which one is on top; the offsets set the position.

Logical properties (`inset-inline-end`, `inset-inline-start`) make these flip correctly when `dir` changes to `ltr`.

## 10. Two problems I faced

**Problem 1: (write yours, for example: duplicate `id="mini-title"`)**
- Cause: the same id was used on two section labels, which is invalid HTML.
- Fix: replaced the id with a reusable class `.eyebrow`.
- Proof: searched the page for the id in DevTools / validator, only unique ids remain.

**Problem 2: (for example: `.muted-text` forced 13px everywhere)**
- Cause: the shared class set a font size, so it overrode the size each component needed.
- Fix: `.muted-text` now only sets the color; sizes come from the component or `.small-text`.
- Proof: compared computed font-size in DevTools for card descriptions (14px) and the page intro (16px).

Replace these with the two problems you actually faced and tested.

## 11. Testing checklist

- Widths: 1440, 834, 390, 320 and the breakpoints 1024, 1023, 640, 639: no horizontal page scroll (only the schedule table wrapper scrolls sideways).
- `dir="ltr"` temporarily: alerts, badge and help link flip; restored to `rtl`.
- 200% zoom at 1440: all links and content reachable.
- Keyboard: Tab reaches every link and both scroll boxes; focus outline is visible.
- Fresh copy of the project: no missing files in the Network tab, `shared.css` loads in both widget pages.
- Long text test: lengthened a card title and description, added an extra card to the grid, then restored the original.

## 12. Screenshots (`screenshots/`)

- Main pages at 1440 / 834 / 390: `index-1440.png`, `index-834.png`, `index-390.png`, and the same for courses, course, schedule, contact (15 images).
- Helper pages: `preview-716.png`, `preview-734.png`, `preview-314.png`, `session-card-682.png`, `session-card-700.png`, `session-card-288.png`.
- Scroll states: `course-1440-sticky.png`, `schedule-1440-sticky-header.png`, `schedule-390-table-scroll.png`, `help-link-bottom.png`.
- Navigation levels: `target-self.png`, `target-parent.png`, `target-top.png`.

## 13. Git

Work is on branch `project-final`, committed step by step: structure and navigation, shared system, each page, responsive, fixes.