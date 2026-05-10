# Ashish Chandra Padala — Portfolio

Personal portfolio website built with pure HTML, CSS, and JavaScript.

---

## 🚀 Deploy to Netlify (3 steps)

### Option A — Drag & Drop (Easiest)
1. Go to [netlify.com](https://netlify.com) and sign up / log in
2. From your dashboard, find the **"Deploy manually"** section at the bottom
3. Drag and drop the entire `portfolio` folder onto that box
4. Done — Netlify gives you a live URL instantly!

### Option B — Connect GitHub (Recommended for updates)
1. Push this folder to a GitHub repository
2. Go to [netlify.com](https://netlify.com) → **"Add new site"** → **"Import an existing project"**
3. Connect your GitHub account and select the repo
4. Build settings (Netlify auto-detects these via `netlify.toml`):
   - **Build command:** *(leave blank)*
   - **Publish directory:** `.`
5. Click **"Deploy site"**
6. Every time you push to GitHub, Netlify redeploys automatically ✅

### Custom Domain (Optional)
1. In Netlify dashboard → **Domain settings** → **Add custom domain**
2. Enter your domain (e.g. `ashishpadala.com`)
3. Follow the DNS instructions Netlify provides

---

## ✏️ Things to Update Before Going Live

Open `index.html` and search for these placeholders:

| Placeholder | What to replace with |
|-------------|----------------------|
| `href="https://github.com"` | Your actual GitHub URL |
| `href="https://linkedin.com"` | Your actual LinkedIn URL |
| `href="https://portfolio.com"` (if any) | Your portfolio/personal site URL |

---

## 📁 File Structure

```
portfolio/
├── index.html      # The entire website (single file)
├── netlify.toml    # Netlify deployment config
└── README.md       # This file
```

---

## 🛠 Making Changes

The site is a single `index.html` file. Open it in any text editor:

- **Update contact info** → search for `ashishpadala@gmail.com`
- **Add a new project** → copy one of the `.project-card` blocks in the Projects section
- **Add a new job** → copy one of the `.exp-item` blocks in the Experience section
- **Change colors** → edit the CSS variables at the top inside `:root { ... }`
