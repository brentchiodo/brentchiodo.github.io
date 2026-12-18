# Korokumu website

Static GitHub Pages files for brentchiodo.github.io. No build, plug-ins or game repository required. All images are local desktop previews and the game icon.

## Before publishing

- Keep [privacy.md](privacy.md) and [privacy.html](privacy.html) in sync. GitHub Pages serves the HTML directly. Update the date in both when the policy changes.
- Check the worldwide 13+ audience against the game, marketing, App Store rating and regional consent requirements for teens. The app does not verify age. Test the ad privacy messages and analytics switch in the release build, including with sharing off.
- Check the production Google Analytics user and event retention periods and reset-on-activity setting. Update both policy files when those settings are known. Verify ad partners, legal grounds, data transfers, deletion options and App Store disclosures against the signed build and service settings.
- Before enabling [BigQuery exports](https://support.google.com/analytics/answer/9358801?hl=en), limit use to gameplay and purchase analysis. Set and test [table expiration](https://cloud.google.com/bigquery/docs/updating-datasets) for one year after export. Check existing tables and any copies separately. Include exported events in deletion requests and change the conditional language in both policy files when exports go live.
- Test the private email links in privacy.html and support.html. Keep requests out of public issues. Delete private correspondence and attachments, including sent copies and trash, within 30 days of closing a case unless legally required to retain them.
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
