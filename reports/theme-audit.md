# Blogger theme audit

Generated from `blogger/archive/thebukitbesi-2026-12-08.xml`.

## Snapshot

- Size: 277.0 KiB
- Lines: 3729
- Blogger sections: 22
- Blogger widgets: 37
- External scripts: 2

## Risk checks

| Severity | Check | Found | Target maximum | Status |
| --- | --- | ---: | ---: | --- |
| high | External jQuery runtime | 0 | 0 | pass |
| medium | Bootstrap Icons dependency | 6 | 0 | review |
| high | Service worker or manifest references | 1 | 0 | review |
| high | History manipulation used as canonicalization | 0 | 0 | pass |
| high | English hreflang pointing at the same URL | 0 | 0 | pass |
| high | Synchronous feed request | 0 | 0 | pass |
| medium | Article-type schema declarations in source | 0 | 2 | pass |

## Prioritized actions

- **Bootstrap Icons dependency:** Replace icon-font usage with a small reviewed inline SVG sprite after shortcode parity is covered.
- **Service worker or manifest references:** Keep the Blogger theme free of cross-origin PWA registration.

## External script sources

- `https://cdn.jsdelivr.net/gh/bukitbesi/xml@v7/asset/src/tbb-script.min.js`
- `https://assets.thebukitbesi.com/pwa/tbb-pwa.min.js`

## Interpretation

This is a deterministic source audit, not a rendered Blogger or field Core Web
Vitals test. Production release still requires a test-blog restore, rendered
metadata review, Lighthouse diagnostics and Search Console monitoring.
