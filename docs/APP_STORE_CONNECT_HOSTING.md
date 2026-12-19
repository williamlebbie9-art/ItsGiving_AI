# Hosting the It’s Giving Privacy and Support pages

The static Apple App Store Connect pages are in `docs/`.

1. In GitHub, open **Settings → Pages** for this repository.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Set branch to `main` and folder to `/docs`, then save. Do this after these changes are merged into `main`.
4. Wait for the Pages deployment to finish. GitHub will show the live site URL in the Pages settings.

Expected URLs after Pages is enabled:

- Landing page: `https://williamlebbie9-art.github.io/ItsGiving_AI/`
- Privacy Policy: `https://williamlebbie9-art.github.io/ItsGiving_AI/privacy.html`
- Support: `https://williamlebbie9-art.github.io/ItsGiving_AI/support.html`

Use the Privacy Policy URL in App Store Connect’s **Privacy Policy URL** field. Use the Support URL as your App Store Connect **Support URL**. Verify that both load publicly in a private/incognito browser after deployment before submitting the app.

## TestFlight uploads

The `ios-release` workflow in `codemagic.yaml` uploads each successful IPA to
TestFlight. In Codemagic, add these secret environment variables to the
`app-secrets` group:

- `APP_STORE_CONNECT_PRIVATE_KEY`: contents of the App Store Connect API `.p8` key
- `APP_STORE_CONNECT_KEY_ID`: API key ID
- `APP_STORE_CONNECT_ISSUER_ID`: API key issuer ID

Create an App Store Connect API key with the **App Manager** role and keep its
private key in Codemagic, not in the repository. The project default build
number is `7`, above the previously uploaded build `6`. The release workflow
uses `7 + BUILD_NUMBER` as Apple's numeric `CFBundleVersion` and checks the
generated IPA's embedded version before publishing, so a stale/default version
fails the build instead of reaching App Store Connect. Uploading to TestFlight
does not submit a release for App Store review.
