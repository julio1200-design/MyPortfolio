# Julio Luis Paz — Portfolio

This is the GitHub Pages-ready copy of the latest saved portfolio, including Koyu Perfume. It is a static HTML, CSS and JavaScript website; no installation or build command is required.

## Publish on GitHub Pages

1. Extract the ZIP to a folder on your computer.
2. Sign in at https://github.com and create a new public repository.
   - For a personal homepage, name the repository **YOUR-USERNAME.github.io** (replace YOUR-USERNAME with your actual GitHub username).
   - Or use a normal repository name such as **portfolio**.
3. Open the repository and choose **Add file → Upload files** (or the upload link in a new empty repository).
4. Upload the **contents** of this extracted folder: index.html, the complete assets folder, README.md and .nojekyll. Do not upload the ZIP itself or wrap everything inside another folder.
5. Commit the files to the main branch.
6. Go to **Settings → Pages → Build and deployment**. Choose **Deploy from a branch**, select **main**, select **/(root)** and click **Save**.
7. Wait for deployment to finish; the Pages settings screen will display the website URL. The usual URL is https://YOUR-USERNAME.github.io/ or https://YOUR-USERNAME.github.io/portfolio/ for a project repository.
8. Open the URL and check the gallery, project details, navigation, CV download and contact links.

Official instructions: https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site

GitHub Pages content is public. Review the included CV, email, phone number and portfolio artwork before publishing. Do not publish private client work unless you have permission.

## File layout

- index.html — original site layout, styles, animation scripts and interactive banner.
- assets/js/content.js — project records, portrait references and contact details.
- assets/projects/ — individual project folders with optimized WebP artwork and SVG covers.
- assets/images/ — banner, portrait, decorative and identity assets.
- assets/documents/cv.pdf — the original CV from the source package.
- .nojekyll — serves static files without Jekyll processing.

All local references are relative to the homepage, so the site can work at the domain root or in a repository subdirectory. The existing inline graphics used by the interactive hero are retained for its animation compatibility. The original WebP artwork is already compressed; it has been preserved to avoid quality loss. Standalone PNGs have been losslessly recompressed.

## Updating your portfolio

Edit project records in assets/js/content.js and replace the matching files in assets/projects/ to refresh your work. Replace assets/images/portrait.webp or assets/images/hero-banner.webp with updated images. Update assets/documents/cv.pdf with your latest CV. To update the live website, upload and commit the changed files to the same branch.

For local testing, open index.html in a browser, or run `python -m http.server 8000` in the extracted folder and visit http://localhost:8000/.

Existing source behavior: the 3D lanyard is a CSS perspective/spring simulation; the Motion Graphics project retains its existing pending state. Contact links open outside services. No server-side functionality is required.
