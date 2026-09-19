# rain-cantare-portfolio

Personal portfolio site for Rainiel Jhon "Rain" Cantare, targeting AI Systems / Automation Engineer roles.

Plain HTML, CSS, and vanilla JavaScript — no framework, no build step, no dependencies. Open `index.html` directly in a browser, or serve the folder as-is from GitHub Pages.

## Structure

```
index.html                          Homepage (About, Skills, Projects, Experience, Education, Contact)
projects/facebook-chat-agent.html   Case study: n8n + Gemini Messenger lead-qualification chatbot
assets/css/style.css                All styling (light/dark theme via CSS custom properties)
assets/js/main.js                   Theme toggle, scroll-reveal, image lightbox
assets/images/                      Favicon, OG image, headshot, project screenshots
```

## Deploying to GitHub Pages

1. Create a public repo on GitHub named exactly `rjcantare.github.io` (empty — no README/.gitignore/license).
2. Push the contents of this folder to that repo's `main` branch (this folder *is* the repo root — don't nest it inside another folder).
3. In the repo's Settings → Pages, confirm it's serving from `main` / root (this is automatic for a `<username>.github.io` repo).
4. Visit `https://rjcantare.github.io/`.
