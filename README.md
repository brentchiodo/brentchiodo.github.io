# Korokumu website

Static GitHub Pages files for brentchiodo.github.io. No build, plug-ins or game repository required. All images are local desktop previews and the game icon.

## Before publishing

- Review the privacy text for the release. Confirm publisher, effective date, launch territories, audience and children's data handling, retention periods, data transfers and processing practices against your production settings. Add a private contact for privacy and deletion requests in privacy.html and support.html. GitHub Issues is public.
- Use your own AdMob publisher record in app-ads.txt. The supplied record is already included.
- Keep signing keys, Firebase configuration files, ad unit credentials and game source out of this repository.

## Publish

1. Create an empty public repository named **brentchiodo.github.io** under **brentchiodo**. Leave README, license and .gitignore unchecked. If that repository already exists, check its contents before proceeding.
2. From this directory run `git push -u origin main`. The SSH remote is already configured.
3. In GitHub open **Settings → Pages → Deploy from a branch**, choose **main** and **/ (root)** and save. Keep Issues enabled if using the public support link.
4. Verify each address in a signed-out browser after deployment. Check that the last one returns a plain text publisher record. Use the homepage for the App Store Marketing URL and check verification in AdMob.

| Use | URL |
| --- | --- |
| App Store marketing | https://brentchiodo.github.io/ |
| App Store support | https://brentchiodo.github.io/support.html |
| App Store privacy and ios-production PRIVACY_URL | https://brentchiodo.github.io/privacy.html |
| AdMob | https://brentchiodo.github.io/app-ads.txt |

Leave REPORT_URL unset unless you have a dedicated private HTTPS report form.
