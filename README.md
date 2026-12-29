# Shrey Bhandari — Portfolio

A production-ready static portfolio built with semantic HTML, one stylesheet and vanilla JavaScript. No build step, no framework lock-in, no external images.

## Pages

- `index.html` — hero, selected work, experience, additional projects, skills, certifications, resumes, achievements, education and contact.
- `projects/factory-vision.html` — flagship computer vision case study.
- `projects/automan-ai.html` — grounded generative AI architecture study.
- `projects/shopping-analytics.html` — end-to-end data analytics case study.

## Run locally

Open `index.html`, or serve the folder:

```bash
python3 -m http.server 8080
```

Then visit `http://localhost:8080`.

## Deploy

### Netlify
Drag the `portfolio` folder into Netlify Drop. No build command, no publish directory.

### Vercel
Import the repository and choose "Other" as the framework preset. Leave the build command empty and set the output directory to the project root.

### GitHub Pages
Push the folder to a repository, then enable Pages from `Settings → Pages → Deploy from a branch`. Use the root folder.

## Resumes

Two one-page PDF resumes are included and linked from the homepage:

- `assets/resume/Shrey-Bhandari-AI-Engineer-Resume.pdf`
- `assets/resume/Shrey-Bhandari-Data-Analyst-Resume.pdf`

Both use the same verified experience and projects, with different emphasis. Update the PDFs whenever the portfolio content changes.

## Before going live

1. Connect a custom domain and update the canonical/OG URLs if desired.
2. Add the actual Power BI dashboard screenshot to the analytics case study. The decorative revenue chart has been removed because the dataset has no date column; do not reintroduce one without real evidence.
3. Add real Factory Vision interface captures if available. Do not invent accuracy figures; the prototype was tested locally without external validation.
4. Keep the Automan AI involvement statement intact: architecture study alongside a senior developer, not sole implementation.
5. Confirm the GitHub profile URL still resolves.

## Design system

- Dark-first editorial palette with a light theme toggle (stored in `localStorage`).
- Accent: signal lime `#c8f26a`; secondary: periwinkle `#93a8ff`.
- Type: Manrope (UI) + Instrument Serif (editorial accents), loaded from Google Fonts.
- Motion respects `prefers-reduced-motion`.
- Responsive at 980px and 760px breakpoints.
- Accessible skip link, visible focus states, labelled controls and semantic landmarks.

## Accuracy rules followed

- Factory Vision is described as a locally tested Phase 1 prototype.
- Planned Raspberry Pi 4 deployment is not presented as completed.
- Automan AI is described as an architecture study with a senior developer.
- No invented revenue, growth or business-impact figures.
- No fake testimonials, clients or production deployments.
- Technologies studied during architecture exploration are marked as dashed chips.


## Resumes

Place both PDFs inside `assets/resume/` using these exact filenames:

- `Shrey_Bhandari_AI_Resume.pdf`
- `Shrey_Bhandari_Data_Resume.pdf`

The homepage hero and contact section already link to both files. If you rename either PDF, update the corresponding `href` in `index.html`.
