# GitHub Pages Static Website

This ZIP contains the already-built static website files only.

## Publish on GitHub Pages

1. Create a GitHub repository.
2. Upload all files from this ZIP to the repository root.
3. Go to **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select your branch, usually `main`, and folder `/root`.
6. Save.

GitHub will publish the site without installing dependencies or running a build.

## Included

- `index.html` — main site entry
- `404.html` — fallback for direct page refreshes
- `assets/` — compiled CSS, JavaScript, and images
- `.nojekyll` — prevents GitHub Pages from processing the site with Jekyll
