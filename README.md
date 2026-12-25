# MD. Sobuj Miah — Portfolio Website

A responsive, single-page professional portfolio designed with a navy-blue and gold corporate theme. It is ready to publish with GitHub Pages.

## Files
- `index.html` — page content and structure
- `style.css` — responsive styling
- `script.js` — mobile navigation and current year
- `assets/` — place your profile photo and CV here

## Before publishing
1. Replace the initials/photo placeholder in the hero with your real professional portrait.
2. Add your CV PDF to `assets/` and add a visible download link if desired.
3. Verify your official college name, exact degree title, employment dates, job title and responsibilities.
4. Keep only skills and duties that accurately reflect your experience.
5. Optionally add genuine project examples, training and certificates.

## Add your photo
Put your photo in `assets/profile.jpg`. In `index.html`, replace:
`<div class="portrait-placeholder"> ... </div>`
with:
`<img class="profile-photo" src="assets/profile.jpg" alt="MD. Sobuj Miah">`

Then add this to `style.css`:
`.profile-photo{width:100%;height:100%;object-fit:cover;display:block}`

## Publish using GitHub Pages (free)
1. Sign in to https://github.com/ or create an account.
2. Create a new **public** repository named `sobujmiah.github.io` (replace `sobujmiah` with your GitHub username).
3. Upload `index.html`, `style.css`, `script.js`, and the `assets` folder to the repository root.
4. Open **Settings → Pages**. Under Build and deployment, choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
5. Wait for GitHub Pages to publish. Your address will be `https://YOUR-USERNAME.github.io/`.

GitHub Pages may take a few minutes to publish. A custom domain is optional and usually costs money.

## Important accuracy note
This starter site uses only the details supplied so far. Confirm all dates, qualifications, responsibilities and claims before publishing. Do not imply Canadian work authorization or guaranteed employment.
