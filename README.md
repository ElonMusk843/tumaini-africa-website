# Tumaini Africa — Website

This is the live source code for the Tumaini Africa charity website — a single self-contained `index.html` file (HTML, CSS, and JavaScript all in one place, no build step required).

## Deploying this site

This folder is ready to deploy as-is on **GitHub + Vercel**:

1. Create a new GitHub repository and upload this entire folder (make sure `index.html` sits at the top level of the repo, not inside a subfolder).
2. Go to [vercel.com](https://vercel.com), sign up with your GitHub account, and click **Add New → Project**.
3. Select this repository and click **Deploy** — no configuration needed, Vercel detects static HTML automatically.
4. Your site goes live at a free `https://your-project-name.vercel.app` URL within about a minute.
5. Every time you edit `index.html` on GitHub (or push a new version), Vercel automatically redeploys the live site within seconds.

## Editing the site later

- All content, styling, and the donation logic live inside the single `index.html` file.
- To change text, images, or the bank details in the donate modal, search for the relevant section (they're clearly commented/grouped) and edit directly on GitHub (pencil/edit icon on the file) or locally in any text editor, then commit the change.
- No `npm install`, build tools, or server are required — it's a plain static site.

## Custom domain

Once deployed on Vercel, go to your Project → **Settings → Domains** and add a domain you own (e.g. `tumainiafrica.org`) to replace the free `.vercel.app` link. Vercel will show you the exact DNS records to add at your domain registrar.
