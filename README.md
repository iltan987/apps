# apps

Public website for the ica2 studio (temporary name): the app list and each app's privacy policy, published with GitHub Pages
at https://apps.ica2.xyz/ (custom domain since 2026-12-12; the old
https://iltan-eymen.github.io/apps/ address redirects there). `CNAME` holds the domain: GitHub wrote it
when the domain was set in the repo's Pages settings, so change the domain there, not by editing the file.
DNS: a DNS-only (not proxied) CNAME `apps` → `iltan-eymen.github.io` in Cloudflare, and the TXT record
`_github-pages-challenge-iltan-eymen` that keeps `ica2.xyz` verified for the org (must stay).

- `filed/privacy/index.md` is the **only** copy of the privacy policy for Filed (formerly "Save to Gallery").
  Edit it here; the Play Console listing and the app link to the published page.
- `save-to-gallery/privacy/` only redirects to it, for app builds that still link to the old address.
- Before publishing changes to a policy, update its "Last updated" date.

Placeholders to replace once decided: the studio name (`ica2`: `title` in `_config.yml` and "made by ica2" in each
policy) and the contact email (each policy's Contact section; the personal Gmail for now).
