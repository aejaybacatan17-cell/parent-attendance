# Parent Attendance QR Entry (GitHub Pages)

This repository contains the **parent-only QR entry page**. It scans the school's existing 64-character parent token QR and securely redirects the parent to the existing PHP parent portal.

## Important architecture

GitHub Pages serves static files only. It cannot run PHP or MySQL. The existing attendance database and parent dashboard therefore remain on the PHP host:

`https://attendance-ngmnhs.site.je/parent.php`

The GitHub Pages page is only the QR entry screen. It does not copy the attendance database or expose a database password.

## Publish

1. Create a **private** GitHub repository.
2. Upload the contents of this folder to the repository root (not the ZIP file itself).
3. Open **Settings → Pages**.
4. Under **Build and deployment**, select **GitHub Actions**.
5. Push to the `main` branch, or run the `Deploy parent portal to GitHub Pages` workflow manually.
6. Open the Pages URL shown in **Settings → Pages**.

The workflow in `.github/workflows/pages.yml` deploys the static parent entry page automatically.

## Security

- Do not upload `config.php`, database credentials, SMS API keys, database exports, or student photos to GitHub.
- Keep the PHP backend and database on the existing PHP host.
- Use a private repository for the source.
- Camera access requires HTTPS. GitHub Pages provides HTTPS.
- The scanner does not save the parent token in browser storage. It sends the token directly to the existing parent portal over HTTPS.

## Backend URL

The destination is configured in `index.html` in the `PORTAL_URL` constant. Change it only if the school's PHP parent portal address changes.
