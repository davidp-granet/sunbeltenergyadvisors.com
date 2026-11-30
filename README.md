# Sunbelt Energy Advisors — first-pass static website

Status: reconstructed engineering starter; not an export or recovery of the original site. No original site source or approved branding was available. All copy and artwork are provisional.

## Run locally

```sh
python3 -m http.server 8000
```

Open http://localhost:8000 from this directory, or open `index.html` directly. No dependencies, JavaScript, build step, analytics or external requests.

## File ownership

- `index.html`: page structure, draft copy and navigation anchors.
- `assets/css/theme.css`: client-specific design tokens.
- `assets/css/site.css`: responsive layout and component styles.
- `assets/images/`: original placeholder SVG artwork and temporary mark; not an official logo or documentary imagery.

## Before publication

- Confirm approved company name, branding, business activities, copy and public contact details.
- Replace provisional illustrations with approved assets. Do not infer facilities, licensing, credentials, or guaranteed outcomes from this draft.
- If a contact form is required, implement a validated server-side endpoint, spam controls, privacy notice and explicit success/error states. There is intentionally no form or fake submission flow.
- Review accessibility, mobile and desktop layout, SEO and hosting headers; remove `noindex, nofollow` only after approval.
- Do not include private transaction documents or internal contact information in the public repository/site.

## Integration

Copy this directory into the repository's designated site directory. All paths are relative. No repository or deployment was modified.
