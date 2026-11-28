# Security policy

## Reporting a vulnerability

Use the private GitHub Security Advisory form at [Report a vulnerability](https://github.com/draarivpatel-ui/foldertrail/security/advisories/new). Do not open a public issue, pull request or discussion with exploit details.

Do not include real Garmin libraries, personal location data, license keys, payment account details or customer information in a report. Use synthetic fixtures and redacted file names.

## Supported versions

| Version | Status |
| --- | --- |
| Latest `main` | Supported |
| Older snapshots | Unsupported |

Foldertrail is a static browser application published for reference. Security fixes are applied to the latest public source snapshot.

## Scope

In scope:

- A crafted BaseCamp, GDB, GFI, GPX, KML or ZIP input that escapes the browser parser's bounds, corrupts memory in the conversion pipeline or produces a file outside the intended export set.
- A content-security-policy, DOM injection or archive-generation flaw that lets hostile file content execute script in the page origin.
- A license-validation bypass that can be performed without breaking the payment provider's cryptography or compromising the provider.
- A service-worker, local file or download-handling flaw that exposes local files beyond the folder the user selected.

Out of scope:

- Data intentionally contained in a library the user selects for conversion.
- Browser, operating-system or Garmin BaseCamp vulnerabilities outside this repository.
- Payment-provider account security or availability.
- The fact that the page processes user-supplied files locally by design.

## Coordinated disclosure

- Acknowledgment target: within 3 business days.
- Initial triage target: within 14 calendar days.
- Fix or mitigation target: within 90 calendar days for confirmed reports, adjusted by mutual agreement when exploitation or user risk requires a different date.

Please allow coordinated disclosure before publishing exploit details. Fixed versions will be listed here with their advisory links.
