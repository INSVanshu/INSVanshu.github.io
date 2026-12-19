# Vanshika Immadi · Portfolio

A single-file portfolio site (`index.html`). No build step, no dependencies. It only loads two Google Fonts (Big Shoulders Display and Figtree).

## Deploy on GitHub Pages

**Option A: your main site at `https://insvanshu.github.io`**
1. On GitHub, create a **public** repository named exactly `INSVanshu.github.io`.
2. Upload `index.html` and `README.md` to it (or push them with git, below).
3. Open the repo's **Settings → Pages**. Under **Build and deployment**, set **Source** to **Deploy from a branch**, choose **main** and **/ (root)**, then **Save**.
4. Wait a minute or two. Your site will be live at `https://insvanshu.github.io`.

**Option B: a project site at `https://insvanshu.github.io/portfolio`**
Same steps, but name the repository `portfolio` (or anything you like). The address then ends with the repo name.

### Using git from your computer
```bash
git init
git add index.html README.md
git commit -m "Add portfolio"
git branch -M main
git remote add origin https://github.com/INSVanshu/INSVanshu.github.io.git
git push -u origin main
```

## Editing
- **Text and links:** edit the HTML in the body of `index.html`. Search for `mailto:`, `github.com`, `linkedin.com` and `tel:` to change contact details.
- **Colors:** the palette is at the top of the `<style>` block (`--ind`, `--org`, `--pnk`, `--ink`, `--blush`).
- **Adding live demos later:** add a link inside a project's `.tags` list or a new `<a class="btn">` next to its heading.

## Notes
- Your phone number and email are public once the site is live. Delete the `tel:` link in the contact section if you'd rather not show it.
- The MRI grid and the email-triage steps are illustrations, and the page says so. Update that wording if you add real demos.
