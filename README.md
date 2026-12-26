# mobile-releases
Published Doory APKs

## Publish an update

Create a stable GitHub release from the latest main commit with a new tag such as
`v1.0.1`. Attach the production-signed universal APK named `Doory.apk` before
publishing, and mark the release as latest. Keep previous tags and files intact.
Everything attached to this repository is public, including test builds.

The Verify Doory APK workflow checks the latest stable release, allows only the pinned v1.0.0
APK as a labeled test build, and writes latest.json for the storefront.
The first production release establishes the signing certificate. Later versions
must match it and increment versionCode. Restrict release access to trusted
publishers. Never upload signing keys. Use Actions → Verify Doory APK → Run
workflow on main to retry. A rejected update leaves the previous listing intact.
