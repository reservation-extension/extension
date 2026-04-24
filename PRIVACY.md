# Privacy Policy — Auto-Booking Cagliari

**Last updated:** 2026-04-24

## Overview

Auto-Booking Cagliari is a browser extension that helps the user book desk reservations on an internal corporate portal (ServiceNow Workplace Reservations) and perform the corresponding office check-in on a secondary internal tool. It operates entirely within the user's browser and their existing authenticated sessions.

## Data collected

**None.** The extension does not collect, store remotely, or transmit any personal data to any server controlled by the developer or any third party.

## Data stored locally on the user's device

The extension saves the following **configuration fields** the user enters in the Options page, using the browser's built-in `chrome.storage.sync` mechanism (the same storage layer Chrome uses for bookmarks and preferences):

- Employee ID (numeric, internal corporate identifier the user enters)
- Places User ID (ServiceNow `sys_id` of the user, 32 hex chars)
- iFactory Approver ID (numeric, internal identifier)
- Excel share URL (optional, for an optional report feature)
- Excel row / user id (optional, for the same feature)
- Team members list (optional, plain usernames, user-entered)

This data is scoped to the user's browser profile and synced across their own devices via the built-in Chrome/Edge sync — **never transmitted to the developer**. The user can clear all stored data at any time via the Options page ("Svuota tutto" button) or by uninstalling the extension.

The extension also uses `chrome.storage.local` for short-lived cached values (ServiceNow CSRF token, captured request templates for internal diagnostics) that never leave the device.

## Network requests

The extension makes HTTP requests **only** to the following domains, all belonging to the user's corporate environment:

- `support-places.accenture.com` — the ServiceNow Workplace Reservations portal
- `ifactory.accenture.com` — the secondary internal office check-in tool
- `myoffice.accenture.com` and `*.officeapps.live.com` — Microsoft 365 endpoints for the optional Excel sync feature
- `graph.microsoft.com` — reserved for future authenticated use, currently unused

All requests carry the user's own authenticated session cookies (SSO), the same cookies the user's browser sends when they open those portals manually. No credentials are ever sent to the extension developer.

## Permissions requested

| Permission | Purpose |
|---|---|
| `storage` | Persist user configuration between sessions |
| `scripting` | Execute small scripts inside the tabs of the corporate portals, to interact with their API like the user would |
| `tabs` | Find/open the corporate portal tabs when the user performs an action |
| `downloads` | Trigger download of local report files (CSV / Excel) when the user clicks the report buttons |
| `declarativeNetRequest` | Adjust the Origin header on API calls to the ServiceNow portal (required for write operations to be accepted) |
| `alarms` | Schedule auto-close of tabs the extension opened in the background, after 2 minutes idle |
| Host permissions to the 5 domains above | Required to read/write on behalf of the user |

## Third-party data sharing

The extension does **not** share, sell, or transmit data to any third party. Operations happen directly between the user's browser and their employer's internal systems.

## Contact

For questions, bug reports, or data-related requests, contact the developer via the channel documented alongside the extension distribution.

## Changes to this policy

If this policy materially changes, a new version will be included in the extension build and the "Last updated" date above will reflect the change.
