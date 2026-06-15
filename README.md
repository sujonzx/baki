# Bakioption — Web3 Portfolio

A single-page portfolio site (`index.html`) — no build step required.

## Deploy on Vercel (GitHub method)

1. Create a new GitHub repository (e.g. `bakioption-portfolio`).
2. Upload the contents of this zip (just `index.html`) to the repo — either via the GitHub web UI ("Add file → Upload files") or:
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/<your-username>/<repo-name>.git
   git push -u origin main
   ```
3. Go to https://vercel.com → "Add New Project" → Import the GitHub repo.
4. Framework Preset: choose **"Other"** (Vercel will detect it as a static site since there's no package.json — no build command needed, output is the root directory).
5. Click **Deploy**. Your site will be live at `https://<project-name>.vercel.app`.

## Contact form note

The contact form sends emails via [FormSubmit](https://formsubmit.co) to **baki.bakioption@gmail.com**.
The **first submission** will trigger a one-time confirmation email from FormSubmit to that inbox — click the activation link in it, otherwise future messages won't be delivered.

## Custom domain (optional)

In your Vercel project → Settings → Domains, add your own domain and follow the DNS instructions shown.
