# Something About Me — Portfolio

A single-file static personal portfolio website for **Kuro** ([@KuroToShiroNeko](https://github.com/KuroToShiroNeko)), deployed on [Vercel](https://www.google.com/search?q=https://kurotoshironeko.vercel.app).

## Live Site

- **Production URL:** [kurotoshironeko.vercel.app](https://www.google.com/search?q=https://kurotoshironeko.vercel.app)
- **Repository:** [KuroToShiroNeko/Something_about_Me](https://github.com/KuroToShiroNeko/Something_about_Me)

## Tech Stack

| Layer | Details |
| :--- | :--- |
| **Markup & Layout** | Single-file static HTML (`kuro_portfolio.html`) |
| **Styling** | \[suspicious link removed\] (v3.4.17 via CDN) |
| **Icons** | [Lucide Icons](https://unpkg.com/lucide@0.460.0/dist/umd/lucide.min.js) (v0.460.0) |
| **Typography** | [Google Fonts](https://fonts.google.com/) (`Inter` and `Playfair Display`) |
| **Media** | Inline base64-encoded images embedded directly in HTML |
| **Hosting** | [Vercel](https://vercel.com/) |

## Repository Structure

```text
Something_about_Me/
├── kuro_portfolio.html   # Main portfolio page
├── vercel.json           # Optional: rewrites "/" to "/kuro_portfolio.html" on Vercel
└── README.md             # Project documentation
```

## Running Locally

Because the site is a self-contained static HTML file with CDN dependencies, no build step or package installation is required:

1. Clone the repository:
   ```bash
   git clone https://github.com/KuroToShiroNeko/Something_about_Me.git
   cd Something_about_Me
   ```
2. Open `kuro_portfolio.html` directly in your browser, or serve it locally:
   ```bash
   npx serve .
   ```

## Deploying on Vercel

Vercel serves `index.html` at the root URL `/` by default. Since the entry file is named `kuro_portfolio.html`, either:

- **Option A — Add `vercel.json`** at the repository root to rewrite `/` to `/kuro_portfolio.html`:
  ```json
  {
    "rewrites": [
      { "source": "/", "destination": "/kuro_portfolio.html" }
    ]
  }
  ```
- **Option B — Rename `kuro_portfolio.html`** to `index.html`.
