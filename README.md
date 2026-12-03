# App Support website

This standalone site uses HTML, CSS and a local icon. It works from a GitHub Pages account site or a project subpath without rebuilding the pages. There are no scripts, web fonts, forms, analytics, cookies or server integrations in the site source.

## Before public hosting

- The pages list Faisal Khan as publisher and link to fksoftlabs@gmail.com. The privacy policy is effective December 2, 2026. Confirm the support inbox is monitored before publishing.
- Review the policy against actual support-inbox retention, email provider safeguards, request handling and any regional notices. Keep placeholder values and proprietary iOS source out of the public repository.
- Copy `index.html`, `.nojekyll`, `assets/` and `apps/` to the root of a dedicated public support repository. GitHub Free supports GitHub Pages on public repositories. The published pages can be served from the repository's root on the selected branch. Use the HTTPS URL GitHub actually assigns and verify both pages signed out. [GitHub Pages setup](https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site)
- Use the resulting privacy and support page URLs in App Store Connect and in `OneStopSignPrivacyPolicyURL` and `OneStopSignSupportURL` in the iOS app’s `App/Info.plist`. Rebuild and test both links. The public email lives in these pages, separately from the app binary.
- GitHub Pages documents its own IP logging for security. Retain that disclosure if using GitHub Pages. [GitHub Pages data collection](https://docs.github.com/en/pages/getting-started-with-github-pages/what-is-github-pages#data-collection)

## Add another app

Add an app card to the root `index.html` and put its own policy and support pages under `apps/<app-slug>/privacy/` and `apps/<app-slug>/support/`. Reuse the shared layout and stylesheet. Audit each app’s data flows before writing its policy. Relative links keep the pages portable across domains and repository paths.
