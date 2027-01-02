# Kumaran Subramaniam — Engineering Leader Portfolio

A responsive personal portfolio for Kumaran Subramaniam, an engineering leader focused on agentic AI, cloud platforms, DevOps, product engineering, and scaling distributed teams.

The site presents professional experience, selected projects, technical skills, education, certifications, leadership strengths, and contact details.

## Features

- Responsive single-page layout
- Dark and light themes with saved preference
- Smooth navigation and reveal animations
- Professional experience timeline
- Featured project case studies
- Technical skills and leadership capability sections
- Downloadable resume
- GitHub, LinkedIn, and email links
- Copy-to-clipboard email button
- GitHub Pages deployment workflow

## Run locally

The project is a static website and does not require a package manager or build step.

From the repository root:

```bash
cd /workspaces/profile
python3 -m http.server 8000 --bind 127.0.0.1
```

Then open:

```text
http://127.0.0.1:8000/index.html
```

Stop the server with `Ctrl+C`.

The page can also be opened directly from the filesystem, but the local server is recommended because it provides a consistent browser environment.

## Deployment

The repository includes `.github/workflows/pages.yml`, which deploys the site to GitHub Pages when changes are pushed to the `main` branch or when the workflow is started manually.

For GitHub Pages deployment:

1. Push the repository to GitHub on the `main` branch.
2. In the repository settings, open **Pages**.
3. Set the source to **GitHub Actions**.
4. Run the **Deploy portfolio to GitHub Pages** workflow if it has not started automatically.

The workflow uploads the repository root as the static site, so `index.html` is served as the home page.

## Project structure

```text
.
├── .github/
│   └── workflows/
│       └── pages.yml       # GitHub Pages deployment workflow
├── index.html              # Portfolio markup, styles, and JavaScript
├── Kumaran_Subramaniam_EngineeringLeader.pdf
└── README.md
```

## Technology

- HTML5
- Tailwind CSS via the Tailwind CDN
- Vanilla JavaScript
- Google Fonts Inter
- GitHub Actions and GitHub Pages

The page loads Tailwind CSS and the Inter font from external CDNs, so an internet connection is required for those resources to display as designed.

## Customize

Edit `index.html` to update the portfolio content:

- Page title and metadata: `<head>`
- Hero and introduction: `#home`
- About and career metrics: `#about`
- Experience timeline: `#experience`
- Featured projects: `#projects`
- Skills: `#skills`
- Contact details: `#contact`
- Theme and page behavior: the inline JavaScript near the end of the file

Replace `Kumaran_Subramaniam_EngineeringLeader.pdf` with an updated resume using the same filename, or update the resume link in `index.html`.

## Contact

- GitHub: https://github.com/skumarandev
- LinkedIn: https://linkedin.com/in/kumaranz
- Email: kumaran.subramaniam@gmail.com
