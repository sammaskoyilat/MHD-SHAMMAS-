# Muhammed Sammas K — Portfolio

A single-page portfolio site (`index.html`) with a network-blueprint theme, built from the CV.

## Deploy to GitHub Pages

1. Create a new repository on GitHub (e.g. `sammas-portfolio`). Don't add a README, .gitignore, or license — this folder already has what's needed.
2. From this folder, run:
   ```bash
   git init
   git add .
   git commit -m "Initial portfolio"
   git branch -M main
   git remote add origin https://github.com/<your-username>/<your-repo>.git
   git push -u origin main
   ```
3. In the repo on GitHub: go to **Settings → Pages**, and under "Build and deployment" set **Source** to **GitHub Actions**.
4. Push to `main` (or re-run the workflow from the **Actions** tab). The included workflow at `.github/workflows/deploy.yml` builds and publishes automatically.
5. Your site will be live at:
   ```
   https://<your-username>.github.io/<your-repo>/
   ```

## Updating the site

Edit `index.html` directly, then:
```bash
git add .
git commit -m "Update portfolio"
git push
```
The GitHub Action redeploys automatically on every push to `main`.

## Adding your photo

Replace the placeholder initials in the hero section: find the `.hero-photo .frame` block in `index.html` and swap the `<span class="initials">MS</span>` line for an `<img src="photo.jpg" alt="Muhammed Sammas K">` tag, then add your photo file (e.g. `photo.jpg`) to this folder.
