# Epoch EthnoEcology website

This folder contains the consolidated Astro website for Epoch EthnoEcology.

## Included pages

- Home
- Services
- Approach
- Experience
- About
- Contact
- Form-submission success page

The approved standalone HTML prototypes were consolidated into shared Astro header, footer, and layout components. Page-specific styles remain separated so the reviewed designs are preserved.

## Run locally

Install Node.js 22.20 or a compatible current Node 22 release. Open a terminal in this folder and run:

```bash
npm install
npm run dev
```

Open the local URL shown in the terminal, normally `http://localhost:4321`.

To test the production build:

```bash
npm run build
npm run preview
```

## GitHub

Create an empty GitHub repository, such as `epoch-website`, then run these commands from this folder:

```bash
git init
git add .
git commit -m "Initial Epoch EthnoEcology website"
git branch -M main
git remote add origin YOUR_GITHUB_REPOSITORY_URL
git push -u origin main
```

## Netlify

1. In Netlify, choose **Add new project** and import the GitHub repository.
2. Use build command `npm run build` and publish directory `dist`.
3. Review the temporary Netlify URL before connecting the domain.
4. After approval, add `epochethnoecology.com` in Netlify domain settings.
5. Preserve all Microsoft 365 email DNS records when adding or changing website DNS records.

## Contact form

The homepage contains a Netlify-compatible form. After the first Netlify deployment, verify that form detection is enabled and configure email notifications for submissions. The dedicated Contact page uses the business email directly.

## Main edit locations

- `src/pages/` contains page content.
- `src/components/SiteHeader.astro` contains the shared navigation.
- `src/components/SiteFooter.astro` contains the shared footer.
- `src/styles/pages/` contains the reviewed page styles.
- `public/images/` contains optimized web images and original source images.
