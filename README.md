# WebDrive · GitHub Pages

Static English landing page, privacy policy and support guide for the Android and Wear OS apps by chrns. All runtime assets are local. No package installation, build, tracking scripts or environment variables are required.

## Preview

Run `python3 -m http.server 8000 --bind 127.0.0.1` in this folder and open <http://127.0.0.1:8000/>. Stop the preview with Ctrl+C.

## Publish to GitHub Pages

1. Review the effective date, the retention of support email, Play services disclosures and the public contact in [the policy](privacy/index.html). Confirm that the in-app information and Google Play Data safety answers match the release.
2. Commit the site, including `.nojekyll`, to the `main` branch of [chrns/webdrive_landing](https://github.com/chrns/webdrive_landing). Push the reviewed commit. Use only the landing page repository. Do not publish keystores, signing secrets or app bundles.
3. Open **Settings → Pages → Build and deployment**. Select **Deploy from a branch**, then **main** and **/ (root)**. Save. Enable **Enforce HTTPS** when available. [GitHub Pages publishing instructions](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site).
4. Wait for the Pages deployment to succeed. Check the three links below in a private browser window without signing in. The privacy page must open directly, without authentication. If GitHub redirects the site to a custom domain, use the final addresses and update the canonical URLs and Open Graph metadata in each HTML file.

## Expected public addresses

- Home — <https://chrns.github.io/webdrive_landing/>
- Google Play privacy policy — <https://chrns.github.io/webdrive_landing/privacy/>
- Support — <https://chrns.github.io/webdrive_landing/support/>

Enter the verified privacy URL in Play Console. Use the home URL as the developer website and alex@chrns.com for support.

## When testing ends

Both [the download section](index.html#download) and [the installation FAQ](support/index.html#testing) currently describe the invitation-only release. Update both when the app becomes public. The Play link uses `com.chrns.webdrive`. Keep the privacy path stable when changing the design or release copy.

The site uses relative navigation so it can be hosted at the repository path or a domain root. The Open Graph image and canonical URLs are absolute. Change those if you rename the repository.
