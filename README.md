# Puluputturi Nithin Reddy — Portfolio

A responsive, accessible portfolio for software systems engineering and AI research.

Built with vanilla HTML, CSS, and JavaScript. It has no runtime framework dependency and includes:

- Responsive desktop and mobile layouts
- Accessible navigation and skip link
- Research, experience, project, publication, and contact sections
- Reduced-motion support

---

## 🚀 Live Local Preview
To preview locally:
```bash
# Using Python
python -m http.server 8080 --directory .

# Open in browser:
http://localhost:8080/
```

---

## 🌐 Deployment Instructions

### Method 1: Deploy to GitHub Pages (Recommended - 100% Free & Permanent)

1. Go to [GitHub.com/new](https://github.com/new) and create a new repository:
   - **Repository Name**: `NithinReddy22.github.io` *(for root domain https://nithinreddy22.github.io)*  
     *(or name it `portfolio` for https://nithinreddy22.github.io/portfolio)*
   - Make it **Public**.
   - Do **NOT** initialize with README or .gitignore (the local folder is already initialized!).

2. Open your terminal in this `portfolio` folder and run:
   ```bash
   git remote add origin https://github.com/NithinReddy22/NithinReddy22.github.io.git
   git push -u origin main
   ```
   *(If your repo is named `portfolio`, use `https://github.com/NithinReddy22/portfolio.git`)*

3. If using `portfolio`:
   - Go to your repository on GitHub &rarr; **Settings** &rarr; **Pages**.
   - Under **Build and deployment** &rarr; **Source**: Select `Deploy from a branch`.
   - Branch: `main` &rarr; Folder: `/ (root)` &rarr; **Save**.
   - Your site will be live within 60 seconds!

---

### Method 2: Deploy to Vercel (Instant 30-Second Deploy)

Run directly in this folder:
```bash
npx vercel
```
Follow the 3 quick prompts (login with GitHub or email), and Vercel will give you a live HTTPS domain immediately (e.g. `nithin-reddy-oasis.vercel.app`)!
