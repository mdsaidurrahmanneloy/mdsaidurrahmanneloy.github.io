# Md. Saidur Rahman Neloy — Portfolio

A static portfolio site. No build step, no framework, no npm. Just three files you
edit by hand plus an `assets/` folder, served straight from GitHub Pages.

Live at: https://mdsaidurrahmanneloy.github.io/

---

## Before you upload: one thing to check

**Clear out the loose source files.** The original images and PDFs are still sitting
in the root of this folder next to `index.html`. Everything in them has been copied,
resized and renamed into `assets/`, so the originals are no longer needed here.
Delete them before uploading, or upload only these five things: `index.html`,
`content.json`, `README.md`, `.nojekyll` and the `assets` folder.

The 16 older certificate scans are now in `assets/certificates/` with the rest, and
the profile photo has been replaced with a clean head-and-shoulders crop on a neutral
background. Nothing else is outstanding.

---

## Folder structure

```
neloy-portfolio-site/
├── .nojekyll              tells GitHub Pages to serve the folder as-is
├── index.html             page structure, all CSS, all JavaScript
├── content.json           every word on the site
├── README.md              this file
└── assets/
    ├── images/
    │   ├── profile/       your portrait
    │   ├── experience/    industrial attachment and workshop photos
    │   └── events/        conference and club event photos
    ├── logos/
    │   ├── institutions/  AUST, DRMC
    │   └── organizations/ IEEE AUST SB, IEEE EDS, AUSTIDC, Banglay Robotics, Oscillon,
    │                      Neural Semiconductor, Proton Mobile, Ulterior Engineering
    ├── projects/
    │   ├── cansat/        transmitter, receiver, 3D model
    │   ├── pcb-design/    schematic and both PCB layers
    │   ├── robotics/      self-balancing robot, block diagram, app, ARC 2.0
    │   ├── embedded-systems/
    │   ├── biomedical/    PPG circuit and output waveform
    │   └── vlsi/          I2C layout, simulation, flip-flop layout
    ├── research/
    │   ├── spr-biosensor/      layer stack, reflectance, field, prism comparison
    │   ├── adaptive-pid/       both Simulink models, the FIS, gain surfaces, step response
    │   └── oxygen-titration/   architecture, bench setup, calibration, SpO2
    ├── certificates/      full-size certificate images (opened in the viewer)
    │   └── thumbs/        440 px copies, same filenames, used in the grid
    └── documents/
        ├── cv/                your CV
        ├── research-papers/   the three accepted conference papers
        └── project-reports/   lab and course reports
```

Everything the site loads lives under `assets/`. All paths in `content.json` are
relative to the project root, so they work the same locally and on GitHub Pages.

---

## Previewing it locally

Opening `index.html` by double-clicking will **not** work. The page fetches
`content.json`, and browsers block that for files opened off the disk. You'll see a
message telling you so.

Run a tiny web server instead. Open a terminal in this folder and run:

```
python -m http.server 8000
```

Then visit `http://localhost:8000` in your browser. Press `Ctrl+C` in the terminal
when you're finished.

---

## Editing the content

Everything you'd want to change is in `content.json`. Open it in any text editor
(Notepad++, VS Code, even Notepad).

Three rules keep the file valid:

- Keep the `"` quotes around text. Change what's between them, not the quotes.
- Items in a list are separated by commas, and the **last** item has no comma after it.
- To empty a whole section, leave its list as `[]`.

If the site shows "Could not load content.json" after an edit, you've almost
certainly lost a comma or a quote. Paste the file into <https://jsonlint.com> and it
will point at the line.

### Adding a publication

Copy an existing block in the `"publications"` list and change the fields. Only
`title`, `venue`, `year` and `status` are required; the rest are optional.

```json
{
  "title": "Full paper title",
  "type": "Conference Paper",
  "venue": "IEEE SOMECON 2027",
  "year": "2027",
  "status": "Accepted",
  "note": "Paper ID 123",
  "summary": "A paragraph in your own words about what the paper does.",
  "document": "assets/documents/research-papers/your-paper.pdf",
  "link": "https://doi.org/...",
  "images": [
    { "src": "assets/research/your-topic/figure.png", "caption": "What the figure shows" }
  ]
}
```

`status` controls the coloured badge. Use **Accepted**, **Published**,
**Under Review** or **In Preparation** — anything else gets the grey badge.

### Adding a project

Same idea, in the `"projects"` list:

```json
{
  "title": "Project name",
  "period": "2027",
  "summary": "One sentence that says what it is. This shows on the closed card.",
  "cover": "assets/projects/your-folder/photo.jpg",
  "tags": ["Tool", "Technique"],
  "points": [
    "One sentence per bullet.",
    "Another bullet."
  ],
  "document": "assets/documents/project-reports/report.pdf",
  "images": [
    { "src": "assets/projects/your-folder/photo.jpg", "caption": "Caption" }
  ]
}
```

`summary` and `cover` are what a visitor sees before opening the card, so they are
worth writing well. `cover` can be any image you already list under `images`.

### Adding photographs

1. Drop the image into the right `assets/` subfolder. Make a new subfolder if none fits.
2. Reference it from `content.json` by its path from the project root.

Keep photos under about 1600 px on the long edge so pages stay quick to load.
Every `images` entry accepts a `caption`, which shows under the thumbnail and again
in the full-size viewer.

`experience`, `leadership`, `grants`, `projects`, `publications` and `thesis` all
take an `images` list. `education`, `experience` and `leadership` also take a `logo`.
If you leave `logo` out, the site draws a neat lettered square instead.

### Adding a certificate

Certificates are stored at two sizes. The full-size file goes in
`assets/certificates/` and a 440 px copy of it, under the **same filename**, goes in
`assets/certificates/thumbs/`. The grid shows the thumbnail and the viewer loads the
full file only when someone clicks a tile, which is what keeps the page light.

Drop both files in, then add a block to `"certificates"`:

```json
{
  "title": "What it is",
  "issuer": "Who gave it",
  "year": "2027",
  "category": "Workshops and Training",
  "img": "assets/certificates/your-file.jpg"
}
```

`category` drives the filter buttons above the gallery. Reuse an existing category
name to file it alongside the others, or invent a new one and a new button appears
automatically. Categories currently in use:

- Research Grants and Fellowships
- Conference Participation
- Industrial Attachments
- Organizational Recognition
- Competition Achievements
- Workshops and Training

If you only have one copy of an image, put it in both folders — it still works, the
page is just heavier. If an image file is missing, that tile is removed quietly
rather than showing a broken thumbnail, and an empty filter button removes itself.

Only the first eight certificates show at first; a "Show all" button reveals the
rest. Change `CERT_FIRST` near the top of the certificates function in `index.html`
if you want a different number.

### Changing your CGPA or other details

`"education"` holds both result fields:

```json
"result": "CGPA 3.42 / 4.00",
"result_extra": "Latest Year CGPA: 3.91"
```

Both render in bold. Leave `result_extra` as `""` if you don't need it.

---

## Publishing to GitHub Pages

The repository is `mdsaidurrahmanneloy/mdsaidurrahmanneloy.github.io`, and Pages
serves the root of the `main` branch.

**Through the website** (easiest):

1. Go to the repository on github.com.
2. **Add file → Upload files**.
3. Drag the contents of this folder in — `index.html`, `content.json`, `README.md`,
   `.nojekyll` and the whole `assets` folder. Browsers preserve folder structure
   when you drag a folder, so drag `assets` as a folder rather than as loose files.
4. Write a short commit message and click **Commit changes**.
5. Wait a minute or two, then open https://mdsaidurrahmanneloy.github.io/ and
   hard-refresh with `Ctrl+Shift+R` so you don't see a cached copy.

**Through Git**, if you'd rather:

```
git add .
git commit -m "Update portfolio"
git push
```

Keep `.nojekyll` in the root. Without it GitHub runs the folder through Jekyll,
which ignores files and folders beginning with an underscore.

---

## How the page is put together

`index.html` holds the structure, the CSS and the JavaScript in one file. On load it
fetches `content.json` and builds every section from it, then wires up the
scroll progress bar, the active-section highlighting in the navigation, the mobile
menu, the certificate filters and the full-size image viewer.

A few things worth knowing if you edit the HTML:

- The typeface is Times New Roman throughout, set once in the `--serif` variable.
- Colours are CSS variables at the top of the stylesheet. Change `--accent` and the
  whole site follows.
- The look is frosted glass over a blue gradient with slowly drifting blobs. The
  glass recipe lives in three variables — `--glass`, `--glass-br`, `--glass-sh` —
  so every panel, card and tile changes together.
- Glass panels are deliberately kept at high opacity (88% down to 62% white) rather
  than the thin, see-through kind. That keeps body text crisp over the moving
  background. If you lighten those values the text gets harder to read, so go
  carefully.
- Panels react to the cursor with a soft highlight, and the background drifts with
  scroll and mouse. All of it switches off under `prefers-reduced-motion`.
- Any text coming out of `content.json` is HTML-escaped before it reaches the page.
- Images load lazily and carry alt text. Certificates load a 440 px thumbnail in the
  grid and the full file only in the viewer, so a first visit pulls well under half a
  megabyte instead of several.
- The hero stat strip comes from `profile.stats` in `content.json`. Edit the numbers
  there when the counts change — nothing works them out automatically.
- The site respects `prefers-reduced-motion`, and there's a print stylesheet that
  expands every collapsed card.
