# Isaac Nyongesa — Developer Portfolio

A responsive, single-page portfolio built with HTML, CSS, and vanilla JavaScript. It introduces Isaac Nyongesa as a self-taught developer and university student, and showcases two projects whose repositories and current state were checked while this portfolio was prepared.

## Files

```text
.
├── index.html
├── style.css
├── script.js
├── README.md
├── IMG-20260925-WA0000.jpg       # Original uploaded portrait, used as-is
└── images/
    ├── imperishable-church.webp  # Capture of the real live church landing page
    └── edutech-dashboard.png     # Capture of the real EduTech admin sign-in screen
```

The design uses a deep navy background, violet/blue highlights, responsive layouts, semantic sections, a mobile menu, reduced-motion support, and small scroll-reveal effects. It has no framework or JavaScript package dependencies. Google Fonts are loaded from Google Fonts, with system fallbacks.

The About section uses the profile details supplied by Isaac: B.Ed (Arts), 4th Year; location Kenya; focus JavaScript and Node.js; and a goal of becoming a skilled full-stack developer. The displayed technology list is limited to HTML5, CSS3, JavaScript, Node.js, Git, and GitHub.

## Project evidence and verification notes

- **Imperishable Crown Bible Baptist Church Website** — public source repository: <https://github.com/isaacnyongesa459-jpg/imperishable-church-website>. Live page checked: <https://isaacnyongesa459-jpg.github.io/imperishable-church-website/index.html>. The screenshot in `images/imperishable-church.webp` is a browser capture of that live landing page.
- **EduTech** — public source repository: <https://github.com/isaacnyongesa459-jpg/EduTech>. Its README and source describe a WhatsApp-first learning-resource service and React admin dashboard. No public running demo was verified. The screenshot in `images/edutech-dashboard.png` is a browser capture of the real local admin sign-in interface from the repository; it is not a screenshot of a deployed production service.
- **CredoConnect / `credotry`** — not included as a project card because the supplied repository URL returned GitHub 404 during verification. The correct accessible repository URL and current implementation are needed before it can be described or shown.
- LinkedIn and YouTube profile links were not supplied, and the Airtime App repository could not be verified; those links/project are therefore not displayed.

The text avoids unsupported claims of employment, advanced mastery, or unverified project features. The hero uses `IMG-20260925-WA0000.jpg` directly, exactly as uploaded, without an edited or retouched copy.

## Preview locally

Open `index.html` in a browser. For a local HTTP preview, run from the repository directory:

```bash
python3 -m http.server 8000
```

Then visit <http://localhost:8000>.

## Publish with GitHub Pages

This repository is served from the root of its `main` branch. Live website: <https://isaacnyongesa459-jpg.github.io/isaac-nyongesa-portfolio/>. Relative asset paths are used so the stylesheet, script, and images work from the project root.
