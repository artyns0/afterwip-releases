# AfterWIP 1.0.14

- License, device and usage requests now trust the operating system's certificate store (Windows certificate store / macOS Keychain) in addition to the bundled roots. This fixes `UNABLE_TO_GET_ISSUER_CERT_LOCALLY`, "Cannot reach the account service" and "Cannot reach the device service" on networks that inspect HTTPS. Certificate validation stays on.
- api.afterwip.com is the primary account endpoint. Only when a request fails before reaching any server (DNS, connection refused, certificate), it is retried once on the original workers.dev endpoint, so no request or quota is ever replayed.
- Licenses tolerate up to 5 minutes of clock difference between the computer and the server (fixes `INVALID_USAGE` / `LICENSE_REQUIRED` after an HTTP 200 on slightly slow clocks).
- Clear panel message when a network certificate is not trusted.

Windows: Adobe CEP-signed, no Authenticode (SmartScreen may warn). macOS: Universal PKG, Adobe CEP-signed, no Apple Developer ID / notarization. Installers never run automatically.

Source 2f30ac46fbfe51ce98a69a3253901f4e62cc6699; signed channels beta and windows-dev-beta, sequence 45, key beta-2026-01.
