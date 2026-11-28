# Isaac Nyongesa — Developer Portfolio

A responsive, multi-page developer portfolio built with semantic HTML, CSS, and vanilla JavaScript. Each primary navigation item opens its own HTML document; the home page contains only short previews of the other pages.

## Pages and shared files

```text
.
├── index.html       # Home and brief previews
├── about.html       # Biography, studies, focus, goals, and approach
├── skills.html      # Six listed skills only
├── projects.html    # Verified projects and Airtime App verification status
├── services.html    # Clearly scoped web services
├── contact.html     # Contact details and email-client form
├── style.css        # Shared responsive visual system
├── script.js        # Shared menu, reveal, year, and contact-form behavior
├── IMG-20260925-WA0000.jpg  # Original uploaded portrait, used as-is
└── images/
    ├── imperishable-church.webp  # Capture of the real live church landing page
    └── edutech-dashboard.png     # Capture of the real EduTech admin sign-in screen
```

The visual direction uses deep navy, violet and electric-blue accents, responsive layouts, subtle reveal effects, and reduced-motion support. There are no framework or package dependencies. Google Fonts load from Google Fonts, with system fallbacks.

The About page uses profile information supplied by Isaac: B.Ed (Arts), 4th Year; location Kenya; focus JavaScript and Node.js; and the goal of becoming a skilled full-stack developer. The Skills page lists only HTML5, CSS3, JavaScript, Node.js, Git, and GitHub. A technology may appear in a verified project’s stack without being represented as one of Isaac’s listed personal skills.

## Project evidence and status

- **Imperishable Crown Bible Baptist Church Website** — public source repository: <https://github.com/isaacnyongesa459-jpg/imperishable-church-website>. Live page: <https://isaacnyongesa459-jpg.github.io/imperishable-church-website/index.html>. The screenshot in `images/imperishable-church.webp` is a capture of that live landing page.
- **EduTech** — public source repository: <https://github.com/isaacnyongesa459-jpg/EduTech>. The repository describes a WhatsApp-first educational-resource service and an admin dashboard. No public running demo was verified. `images/edutech-dashboard.png` shows the actual admin sign-in interface, not a deployed production service.
- **Airtime App** — included by name at Isaac’s request. Its accessible source repository, screenshot, implementation details, technology stack, and any live demo have not been verified; no link or feature claims are presented until verification.

LinkedIn and YouTube are not linked because profile URLs have not been supplied. Existing GitHub, Facebook, and Instagram links are retained from the portfolio source.

## Contact form behavior

The Contact page is static on GitHub Pages and does not send or store submissions on a server. After browser validation, the form opens the visitor’s configured email app with a prefilled message addressed to `isaacnyongesa459@gmail.com`. Visitors can also use the displayed direct email and phone links.

## Preview locally

From the repository directory, run:

```bash
python3 -m http.server 8000
```

Then open <http://localhost:8000>. Each page can also be opened directly, for example `/about.html` or `/projects.html`.

## Publish

GitHub Pages serves the root of the repository’s `main` branch. Relative links and asset paths are used so all six pages and images work under the project site path: <https://isaacnyongesa459-jpg.github.io/isaac-nyongesa-portfolio/>.
