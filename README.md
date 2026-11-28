# SOLTECH website

Six static pages, no build tools or database. Open index.html in your browser to preview.

## Customize before publishing
1. Put your approved logo, photographs and package images in `images/`. Put approved PDFs in `documents/`.
2. Open `js/config.js` in a text editor. Replace empty strings with the appropriate paths or links. Example: `"logo": "images/official-logo.png"`. Use forward slashes and exact capitalization.
3. Set `teamNames` and `teamPhotos` in the order CEO, Operations & Technical Manager, Sales & Administration Manager. Obtain permission before publishing personal information.
4. For each package, edit `name`, `price`, `specs` (e.g. `["Specification 1", "Specification 2"]`), `image`, and optionally `formUrl`. Do not invent specifications.
5. Set `projects` entries with `title`, `description`, `pdf`, `images` (array of paths). Example PDF: `documents/project.pdf`. Only publish material approved for public release.
6. Set `formUrl` to your public Google Forms responder URL (not the editor link), social links to official pages, and email/phone to approved business contact details. The selected package is displayed on the contact page but is not automatically inserted into Google Forms; use package-specific prefilled form URLs if desired.
7. The map currently shows the general P.I. Garcia area; replace mapUrl with the verified Google Maps embed URL and mapLink with the verified location link.
8. The included vector illustrations and logo are original temporary graphics, not actual company photos or official branding. Replace as desired. Edit HTML for page text; CSS variables are not used, so search the stylesheet for color values to adjust branding.

## Publish on GitHub Pages
1. Create a public repository named SOLTECH on your GitHub account.
2. Extract the ZIP. Upload the contents of the SOLTECH folder (not the enclosing folder) into the repository root. Ensure index.html is visible at the root. Commit changes.
3. Open repository Settings > Pages. Under Build and deployment select Deploy from a branch, main, /(root), then Save.
4. Open the published link shown in Settings > Pages after deployment succeeds.
5. To update, edit or upload changed files and commit again.

Official instructions: https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site

## Content references
- https://sites.google.com/bipsu.edu.ph/engineering-management-company/home/soltech
- https://sites.google.com/bipsu.edu.ph/engineering-management-company/home/soltech/about-us
- https://sites.google.com/bipsu.edu.ph/engineering-management-company/home/soltech/click-for-inquiries
- https://sites.google.com/bipsu.edu.ph/engineering-management-company/home/soltech/project-soltech

All copy is paraphrased or newly written. No classmate code was copied. The site is an academic project; do not represent it as a verified operating business without authorization. External integrations need real URLs and testing before launch.
