# Security & Installer Verification Policy

PandaOffice takes binary integrity, data safety, and user privacy seriously across all products (**Drecov**, **Drepair**, and **Gifify**) and public repositories.

## Official Download Sources

Only download PandaOffice installers from verified PandaOffice domains or this official GitHub organization:

- **Official Websites:** `https://www.pandaoffice.com/` · `https://drecov.pandaoffice.com/` · `https://repair.pandaoffice.com/` · `https://gif.pandaoffice.com/`
- **Official GitHub Releases:** `https://github.com/PandaOffice/drecov-releases/releases`

Do **not** run cracked builds, third-party repacks, or unofficial mirrors, which frequently bundle adware or tamper with disk-access routines.

## Verifying Installer Integrity (SHA-256)

Every official Drecov release on GitHub publishes `SHA-256` checksums for both Windows (`.exe`) and macOS (`.dmg`) packages. Before running an installer, verify its hash locally:

### Windows (PowerShell)

```powershell
Get-FileHash .\Drecov_for_Win.official.exe -Algorithm SHA256
```

### macOS (Terminal)

```bash
shasum -a 256 ~/Downloads/Drecov_for_Mac.official.dmg
```

Confirm that the output matches the digest listed on the [Latest Release](https://github.com/PandaOffice/drecov-releases/releases/latest) page, and ensure your operating system recognizes the verified publisher signature.

## Reporting a Security Vulnerability

**Please do not report suspected security vulnerabilities in public GitHub Issues.**

If you discover a potential vulnerability in a PandaOffice installer, desktop application, web service, or open-source repository:

1. Submit a confidential report via our **[Private Support & Security Desk](https://support.pandaoffice.com/support/contact?utm_source=github&utm_medium=referral&utm_campaign=drecov&utm_content=security_policy)** or email **[support@pandaoffice.com](mailto:support@pandaoffice.com)** with `[SECURITY]` in the subject line.
2. Include the product or repository name, version number, operating system, reproduction steps, and proof-of-concept details (without exploiting user data).
3. Our engineering team reviews security reports promptly and coordinates verification and remediation privately before any public disclosure.
