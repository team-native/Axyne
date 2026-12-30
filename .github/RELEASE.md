# Signed GitHub releases

Pushing a `vMAJOR.MINOR.PATCH` tag on a commit from `main` builds and tests Windows x64 and macOS, signs both platforms, notarizes the macOS packages, and publishes the installers as a GitHub Release. The tag supplies the version (for example, `v0.1.1` builds version `0.1.1`). A missing signing configuration or failed signature/notarization check stops publishing.

## Windows: GlobalSign with Azure Key Vault HSM

The Windows build signs through AzureSignTool. GlobalSign's code-signing private key stays in an HSM-backed Azure Key Vault and is not exported to a PFX file.

1. Order a GlobalSign Code Signing certificate with the HSM option.
2. Create a Premium Azure Key Vault and generate a non-exportable RSA-HSM key/certificate request. Submit its CSR to GlobalSign and merge the issued certificate into that Key Vault certificate.
3. Register an Entra application/service principal. Add a federated credential with issuer `https://token.actions.githubusercontent.com`, audience `api://AzureADTokenExchange`, and subject `repo:team-native/Axyne:environment:release`.
4. Grant that principal only the Key Vault data-plane permissions needed to read the certificate and sign with its key (`Certificates: Get`, `Keys: Sign`).
5. Create a GitHub Environment named `release`. Add the five values below as **environment variables** under **Settings → Environments → release → Variables**.

| Variable | Value |
| --- | --- |
| `AZURE_CLIENT_ID` | Entra application/client ID used by the federated credential |
| `AZURE_TENANT_ID` | Microsoft Entra tenant ID |
| `AZURE_SUBSCRIPTION_ID` | Azure subscription containing the Key Vault |
| `GLOBALSIGN_KEY_VAULT_URL` | Vault URL, for example `https://axyne-signing.vault.azure.net/` |
| `GLOBALSIGN_CERTIFICATE_NAME` | Certificate name inside that Key Vault |

The workflow uses GitHub OIDC for Azure login, so it does not need an Azure client-secret or a PFX/password secret for Windows signing. The service principal and federated credential must match the `release` GitHub Environment subject exactly.

## macOS: Apple signing and notarization

Add these under **Settings → Secrets and variables → Actions**. Keep the certificate and credentials in GitHub Secrets; do not put them in the repository or a pull request.

| Secret | Value |
| --- | --- |
| `APPLE_CERTIFICATE_P12_BASE64` | Base64 text of a PKCS#12 file containing the Developer ID Application and Developer ID Installer certificates and private keys. On macOS: `base64 -i signing.p12 | tr -d '\n'`. |
| `APPLE_CERTIFICATE_PASSWORD` | Password for the PKCS#12 file. |
| `APPLE_APPLICATION_SIGNING_IDENTITY` | Full Keychain identity, for example `Developer ID Application: Company Name (TEAMID)`. |
| `APPLE_INSTALLER_SIGNING_IDENTITY` | Full Keychain identity, for example `Developer ID Installer: Company Name (TEAMID)`. |
| `APPLE_TEAM_ID` | Apple Developer team ID. |
| `APPLE_ID` | Apple ID used for notarization. |
| `APPLE_APP_SPECIFIC_PASSWORD` | App-specific password for that Apple ID. |

## Release

After the Azure and Apple settings are configured, push a version tag such as `v0.1.1` to a commit already on `main`. The workflow publishes the signed Windows installer and signed/notarized macOS `.pkg` and `.dmg` only after both platform jobs succeed.

The existing `build.yml` workflow continues to build and test branch/PR changes. Only this tag-triggered workflow publishes a release.
