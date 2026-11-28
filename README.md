# Isaac Nyongesa — Developer Portfolio

A responsive, single-page portfolio built with HTML, CSS, and vanilla JavaScript. It introduces Isaac Nyongesa as a self-taught developer and university student, and showcases two projects whose repositories and current state were checked while this portfolio was prepared.

## Files

```text
.
├── index.html
├── style.css
├── script.js
├── README.md
├── IMG-20260925-WA0000.jpg       # Original uploaded portrait; kept unchanged
└── images/
    ├── profile.jpg               # Edited portrait for the hero
    ├── imperishable-church.webp  # Capture of the real live church landing page
    └── edutech-dashboard.png     # Capture of the real EduTech admin sign-in screen
```

The design uses a deep navy background, violet/blue highlights, responsive layouts, semantic sections, a mobile menu, reduced-motion support, and small scroll-reveal effects. It has no framework or JavaScript package dependencies. Google Fonts are loaded from Google Fonts, with system fallbacks.

## Project evidence and verification notes

- **Imperishable Crown Bible Baptist Church Website** — public source repository: <https://github.com/isaacnyongesa459-jpg/imperishable-church-website>. Live page checked: <https://isaacnyongesa459-jpg.github.io/imperishable-church-website/index.html>. The screenshot in `images/imperishable-church.webp` is a browser capture of that live landing page.
- **EduTech** — public source repository: <https://github.com/isaacnyongesa459-jpg/EduTech>. Its README and source describe a WhatsApp-first learning-resource service and React admin dashboard. No public running demo was verified. The screenshot in `images/edutech-dashboard.png` is a browser capture of the real local admin sign-in interface from the repository; it is not a screenshot of a deployed production service.
- **CredoConnect / `credotry`** — not included as a project card because the supplied repository URL returned GitHub 404 during verification. The correct accessible repository URL and current implementation are needed before it can be described or shown.

The text intentionally avoids claims of employment, qualifications, advanced mastery, or features that could not be confirmed. The portrait in `images/profile.jpg` is an edited version of the uploaded photograph; the original file remains unchanged at the repository root.

## Preview locally

Open `index.html` in a browser. For a local HTTP preview, run from the repository directory:

```bash
python3 -m http.server 8000
```

Then visit <http://localhost:8000>.

## Publish with GitHub Pages

This repository can be served directly from the root of its `main` branch because it contains `index.html` at the top level. In GitHub, open **Settings → Pages**, choose **Deploy from a branch**, select **main** and **/(root)**, then save. Once the Pages deployment completes, verify the published URL from the Pages settings. Relative asset paths are used so the stylesheet, script, and images work from the project root.
