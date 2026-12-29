# Signed GitHub releases

Pushing a `vMAJOR.MINOR.PATCH` tag on a commit from `main` builds and tests Windows x64 and macOS, signs the installers, notarizes the macOS packages, and publishes the installers as a GitHub Release. The tag supplies the version (for example, tag `v0.1.1` builds version `0.1.1`). The job stops before publishing if a signing secret is missing or any signature or notarization step fails.

## Repository Actions secrets

Add these under **Settings → Secrets and variables → Actions** before pushing a release tag.

| Secret | Value |
| --- | --- |
| `WINDOWS_CERTIFICATE_PFX_BASE64` | Base64 text of the Authenticode PFX, including its private key. Create with `[Convert]::ToBase64String([IO.File]::ReadAllBytes('codesign.pfx'))` in PowerShell. |
| `WINDOWS_CERTIFICATE_PASSWORD` | Password for that PFX. |
| `APPLE_CERTIFICATE_P12_BASE64` | Base64 text of a PKCS#12 file containing the private keys and Developer ID Application and Developer ID Installer certificates. On macOS: `base64 -i signing.p12 | tr -d '\n'`. |
| `APPLE_CERTIFICATE_PASSWORD` | Password for the PKCS#12 file. |
| `APPLE_APPLICATION_SIGNING_IDENTITY` | Full Keychain identity, for example `Developer ID Application: Company Name (TEAMID)`. |
| `APPLE_INSTALLER_SIGNING_IDENTITY` | Full Keychain identity, for example `Developer ID Installer: Company Name (TEAMID)`. |
| `APPLE_TEAM_ID` | Apple Developer team ID. |
| `APPLE_ID` | Apple ID used for notarization. |
| `APPLE_APP_SPECIFIC_PASSWORD` | App-specific password for that Apple ID. |

Keep the PFX/PKCS#12 files and passwords in Actions secrets. Do not commit certificates or credentials to the repository.

## Release

After the secrets are configured and a commit is on `main`, push a version tag such as `v0.1.1` pointing to that commit. The workflow publishes the signed Windows installer, signed and notarized macOS `.pkg`, and signed and notarized macOS `.dmg` after both platform jobs succeed.

The repository's existing CI workflow continues to create unsigned test artifacts for branch and pull request builds; only this tag-triggered workflow publishes a release.
