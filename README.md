# NEXUS PULSE Update Channel

This public repository hosts the public update manifest for NEXUS PULSE.
The application installer is distributed as a GitHub Release asset; source code and private application data must never be uploaded here.

## Update endpoint

After GitHub Pages is enabled and deployed:

`https://arsalanjavadi8686-cpu.github.io/nexus-pulse-updates/latest.json`

## Release asset convention

For version `X.Y.Z`, create a GitHub Release tagged `vX.Y.Z` and attach:

`NEXUS-PULSE-Setup.exe`

The manifest URL must point to that exact release asset and its SHA-256 must be calculated from the final installer.

## Security

- Public HTTPS manifest only.
- Installer downloads from GitHub Releases.
- SHA-256 is required and verified by the desktop updater.
- Never commit access tokens, signing keys, customer data, databases, or application source code.
