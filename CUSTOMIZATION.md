# WePod Android customization

This source tree is customized from the supplied WebGPT app source archive.

## App identity and defaults

- Android application ID: `com.hamedsbt.webapp.wepod`
- Gradle namespace remains `org.webgpt.app` so the existing Kotlin packages and generated `R`/`BuildConfig` imports remain stable.
- Homepage: `https://pod.ir/`
- Default allowed domains: `pod.ir`, `wepod.ir`
- Any configured domain also permits its subdomains using an exact hostname boundary.
- HTTP(S) hosts outside the allowlist are opened in the Android default browser.
- `mailto:`, `tel:`, `sms:`, `geo:`, `intent:` and `market:` links retain external-handler behavior.
- `file:` and `content:` top-level navigation remains blocked.

## In-app allowlist

Open Settings > Website access. Enter one hostname per line and tap **Save allowed domains**. Use hostnames only, not URL paths or schemes. **Restore defaults** removes the saved override and restores `pod.ir` and `wepod.ir`.

The custom allowlist applies to top-level and iframe navigation. OAuth hosts are handled separately and are permitted during recognized authentication flows; they are not added to the user's editable defaults. The JavaScript bridge remains restricted to the first-party site hosts (`pod.ir` and `wepod.ir`) rather than every user-added domain.

## GitHub Actions signing secrets

Add these four repository Actions secrets with exactly these names:

- `ANDROID_KEYSTORE_BASE64`: Base64-encoded JKS/PKCS12 keystore bytes.
- `ANDROID_KEYSTORE_PASSWORD`
- `ANDROID_KEY_ALIAS`
- `ANDROID_KEY_PASSWORD`

Generate the base64 value, for example:

```bash
base64 -w 0 release-keystore.jks
```

The workflow decodes the keystore into `app/release-keystore.jks`, builds the `armeabi-v7a` and `arm64-v8a` release APKs, verifies both signatures, removes the temporary keystore, and uploads:

- `wepod-armv7-release.apk`
- `wepod-arm64-release.apk`
- `SHA256SUMS.txt`

Workflow: `.github/workflows/android-release.yml`

The workflow runs on pushes to `main`, version tags (`v*`), and manual dispatch. Release builds require all four secrets. Do not commit the keystore or passwords.

## Preserved upstream behavior

The customization leaves the existing WebView implementation, popup manager, file chooser, download/blob transfer handlers, share relay, WebView provider manager, and their related permissions intact. OAuth-specific host handling is separated from the user-managed site allowlist.

## Before distributing

- The inherited in-app update checker still points to `MrHuaweiFan/WebGPT` through `SiteConfig.RELEASES_REPO`. Change that constant to your own GitHub repository before enabling update checks for public distribution.
- WebGPT's page scripts and composer selectors are still tailored to the upstream website. Confirm the DOM and file-upload behavior on `pod.ir`/`wepod.ir`; adjust `SiteConfig.COMPOSER_SELECTORS` and the page scripts if those sites use a different interface.
- The Android package identity is changed through Gradle `applicationId`. The Kotlin/Android resource namespace intentionally remains `org.webgpt.app` to avoid a risky mass rename of upstream source imports; the installed package name is `com.hamedsbt.webapp.wepod`.
