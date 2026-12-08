# MIDETH GROUP Website

A responsive, static multi-page corporate website prepared for deployment to GitHub and Cloudflare Pages.

## Files
- `index.html` — homepage
- `about.html` — company overview and principles
- `businesses.html` — five business focus areas
- `projects.html` — initiatives, including PRAGYA
- `leadership.html` — governance and leadership placeholder
- `contact.html` — contact information and form placeholder
- `assets/styles.css` — responsive styling
- `assets/script.js` — mobile navigation and footer year
- `assets/favicon.svg` — site icon

## Deploy to Cloudflare Pages
1. Upload the contents of this folder to the root of a GitHub repository.
2. In Cloudflare, go to Workers & Pages → Create → Pages → Connect to Git.
3. Select the GitHub repository.
4. For a plain static site, leave the build command empty and set the build output directory to `/` (or the repository root, as prompted).
5. Deploy.
6. Add the intended custom subdomain in the Pages project's Custom domains section and follow the DNS instructions.

## Important before public launch
- Confirm the company's registered legal name and whether "MIDETH GROUP LIMITED" is the exact registered name. The current site uses "MIDETH GROUP" as the brand and does not assert incorporation status.
- Confirm the description and current development status of PRAGYA before publication.
- Add approved company email, phone number and office address to `contact.html`.
- The enquiry form is intentionally disabled. Connect it to an approved form service or backend before enabling it.
- Add only verified leadership names, titles, project statuses, certifications and claims.
- Review the privacy notice and any applicable legal disclosures before collecting visitor data.
- Confirm the PRAGYA domain administrator authorises creation of `mideth.pragyacontrol.com`. Do not change existing DNS records without permission.

## Editing
Use GitHub's web interface on mobile to edit a file, then commit the change. Changes committed to the connected repository can trigger a new Cloudflare deployment.
