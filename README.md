# Immunefi Web/App Hunt — Arkham (Starter Repo)

Private repo template to document web/app bug bounty work (Immunefi). Tailored for **Arkham** (Web/App program), but reusable for other targets.

> Keep this repository **PRIVATE**. Do not publish PoCs or findings publicly without explicit program approval (Responsible Publication).

## Quick Links (fill these)

- **Program Page**: <ADD_ARKHAM_PROGRAM_URL>
- **Impacts in Scope**: <ADD_LINK_OR_SUMMARY>
- **Scope (Web/App)**: <ADD_LINK_OR_NOTES>
- **Rules / Prohibited Activities**: <ADD_LINK_OR_BULLETS>

## Research Session

- **Researcher**: <your handle>
- **Date**: 2025-08-25 11:51 
- **Timezone**: Australia/Melbourne (AEST/AEDT)
- **Tools**: Browser DevTools, cURL, Burp (optional), Postman (optional)

## Structure

```
.
├─ README.md
├─ docs/
│  ├─ operational_security.md
│  └─ report_guidelines.md
├─ templates/
│  ├─ report_immunefi.md
│  └─ checklist_webapp.md
├─ recon/
│  ├─ endpoints.md
│  ├─ params.md
│  └─ notes.md
├─ findings/
│  └─ .keep
├─ poc/
│  ├─ clickjack.html
│  ├─ cors_exfil.html
│  └─ open_redirect.html
├─ scripts/
│  ├─ curl_headers.sh
│  └─ sanitize.sh
├─ .github/
│  └─ ISSUE_TEMPLATE/
│     ├─ lead.md
│     └─ finding.md
├─ .gitignore
└─ COMMIT_CONVENTIONS.md
```

## How to use

1. Create a **private GitHub repo**, then add this starter.
2. Record recon in `recon/` while browsing targets. Keep timestamps.
3. For each lead or finding, create a folder under `findings/ARKHAM-YYYYMMDD-<short>` with `report.md`, `poc/`, `evidence/`.
4. Write up using `templates/report_immunefi.md`, mapping impact to the program's **Impacts in Scope**.
5. Submit on Immunefi; keep your dashboard status linked in the finding folder.

## Safety & Compliance

- **No third-party testing**, **no DoS**, **no high-traffic automation**, **no social engineering**.
- **PoC required** for all severities.
- **Do not include secrets** in the repo. Mask tokens and redact PII where not needed.
- **Responsible publication**: follow the program's policy before disclosing anything publicly.
