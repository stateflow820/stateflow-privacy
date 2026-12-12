# StateFlow Privacy Policy

**Effective date:** 12 December 2026

**Contact:** stateflow.support@gmail.com

StateFlow is a Chrome extension for developers. It watches the API responses of websites you choose, works out their shape, and lets you replace those responses with mock data while you test, and share those mock rules with your teammates. This policy explains what it does with that data.

## The short version

- StateFlow only looks at traffic on sites **you have turned on**.
- Everything it records stays **in your browser, on your device**, unless you copy, download or save it yourself.
- StateFlow sends **nothing** to us or to anyone else. It has no servers, no accounts, no analytics and no tracking.
- Data leaves your browser only when **you** export it, download it, copy it to the clipboard (including share codes), or save rules to a folder you pick.

## What data StateFlow processes

StateFlow does nothing on a site until you click **Enable Origin** for it and approve Chrome's permission prompt. After that, on that site only, it reads the page's own `fetch` and `XMLHttpRequest` traffic in the top-level page (not in iframes):

- request method and URL
- response status, content type and headers
- the response body, **if it is JSON** and no larger than 1 MB (larger or non-JSON bodies are not stored)
- for GraphQL requests: the operation name and type

Before anything is saved, StateFlow removes sensitive data:

- The headers `Authorization`, `Cookie`, `Set-Cookie` and `Proxy-Authorization` are dropped.
- JSON fields and URL query parameters named `password`, `token`, `access_token`, `refresh_token`, `secret`, `apikey` or `authorization` (any capitalisation), plus any extra names you add in Settings, are replaced with `"[redacted]"`, `0` or `false`.

## Where it is stored and for how long

All data is stored in your browser profile, using the extension's own IndexedDB database and Chrome extension storage. Nothing is synced.

| Data | Kept until |
|---|---|
| Captured requests | You clear them. Also trimmed automatically: at most 200 per site per browser session (you can lower this to 50), and at most 50 MB in total, oldest removed first. |
| Inferred response shapes (field names and types, no values) and saved path patterns | Shapes are removed when you use Clear All or remove the extension; saved path patterns are kept until you delete them or remove the extension. |
| Mock rules you create or import | You delete them. |
| Audit reports | The newest 5 per site are kept; older ones are removed automatically. You can also delete them. |
| Site on/off state and the active rules for each site | You remove the extension. |
| Folder information for each site (the folder's name, how its site addresses map to yours, which rules were last saved to or loaded from it, and the last save and load times; never file contents or access to the folder) | You use **Clear All**, or remove the extension. |
| Running-audit state and temporary audit rules | The end of the browser session. |
| Settings (extra redaction names, capture limit) | You change them or remove the extension. |

## How to delete your data

- **Settings → Clear Session**: deletes captures for the current site from this browser session.
- **Settings → Clear Origin** (or the clear button in Requests, or **Clear Site Captures** in the storage-full banner): deletes all captures for the current site.
- **Settings → Clear All** (then **Confirm Clear All**): deletes every capture, every inferred response shape, every audit report, **and the folder information** for every site.
- **Rules → Delete**: deletes one mock rule.
- **Audit → Audit Report History → Delete**: deletes one audit report.
- None of the clear actions delete mock rules or settings.
- No clear action deletes share codes you copied, scenario files you downloaded, or files in a `.mockrules` folder. Once written, those are outside StateFlow's control.
- **Removing the extension** from Chrome deletes all data StateFlow stored in your browser. It does not delete files you saved, such as scenario files or a `.mockrules` folder.

## What leaves your browser, and only when you ask

- **Export rules**: downloads a JSON file of your mock rules (for one site or all sites), or copies it to the clipboard.
- **Export audit report**: downloads one audit report as a JSON file.
- **Copy buttons**: copy a response or diff to your clipboard.
- **Share**: you choose up to 50 rules for one site, and StateFlow builds a share code that you copy with **Copy share code**, or a scenario file that you download with **Download .stateflow.json**.
- **Folder** → **Save to folder**: when you click **Pick folder & Save**, StateFlow writes rule files to a `.mockrules` folder you pick with Chrome's folder picker.

Exported files contain the mock rules or report you chose, including response data from your sites (already redacted as described above). Where they go next is up to you.

Share codes, scenario files and `.mockrules` folders contain the selected rules: what each rule matches (request addresses and paths, which can reveal internal host names), the response body, status and headers other than `Authorization`, `Cookie`, `Set-Cookie` and `Proxy-Authorization`, the preset and its settings, and the date the rule was created. They also contain the address of the site the rules were made on and, for a share code or scenario file, its title if you gave one and the StateFlow version. They never contain captured requests, request bodies, cookies or other browser data. Response bodies are shared as they are, so check them for personal data before you share. Anyone who has a code or file can read it, and it cannot be revoked. StateFlow never sends them anywhere: sharing works only by copy and paste and by files, and StateFlow makes no network requests of its own.

**Opening a shared scenario or loading a `.mockrules` folder** reads only the text, file or folder you give it. Rules new to this browser are added disabled; a rule you already have keeps its on/off state. A folder load can also update or remove rules you earlier saved to or loaded from that folder; the preview shows each change before you apply it.

## Permissions

- **sidePanel**: shows StateFlow's interface in Chrome's side panel.
- **storage**: saves site settings and active rules on your device.
- **scripting**: adds StateFlow's capture and mocking scripts to sites you enable, and only those.
- **activeTab**: lets StateFlow read the address of the current tab when you click its toolbar icon, so it knows which site you are looking at.
- **Site access (optional, http and https)**: requested one site at a time, only when you enable a site or turn on mocking. You can revoke it at any time in Chrome's extension settings.

Sharing adds no permissions. Opening a shared scenario or loading a folder never asks for site access; the site must already be enabled. To save or load a `.mockrules` folder, you pick the folder with Chrome's folder picker each time, and Chrome may ask you to allow access to it. StateFlow does not keep that access afterwards.

## Changes

If this policy changes, we will update the effective date above and publish the new version with the extension.
