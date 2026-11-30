# Verification record

Tested on 30 November 2026 for the public [Cloudflare prototype](https://ootp-namibia.pages.dev).

## Deployed Cloudflare checks

- GitHub Actions successfully built, tested and deployed the private repository to Cloudflare Pages.
- A synthetic enquiry submitted through the public form returned a receipt and was verified in D1.
- The protected inbox API returned HTTP 200 and contained the saved record. The synthetic record was closed after verification.
- Unauthorised inbox access returned HTTP 401.
- Public pages retain prototype labelling and search-engine exclusion; enquiry records remain access-key protected and are not sent to the Office of the President.

## Layout coverage

- Every one of the 29 routes was opened at 390px and 1440px widths.
- Home, enquiries, contact, Presidency, newsroom and documents were also checked at 320, 390, 768, 1024, 1440 and 1920px widths.
- Final release pass: eight page types at 320, 390, 768, 920, 1024, 1440 and 1920px, for 56 combinations. No overflow or broken images were found.
- Tablet navigation switches to the compact menu through 1050px, keeping the brand readable.
- No horizontal page overflow remained. Each route has one main heading. The initially empty source on the hidden media lightbox was removed.
- Desktop and phone views were visually inspected. The enquiry form appears directly after its compact mobile title; input text is at least 16px and category controls use two columns where space allows.
- The constitutional feature was refined to balance two institutional photographs with its text. Its stacked tablet and phone layouts passed checks at 320, 390, 768, 920, 1024, 1440 and 1920px without horizontal overflow. See the [desktop illustration](images/constitutional-desktop.png).

These are viewport tests using the supported browser runtime, not physical-device or all-browser certification.

## Interactions checked live

- Required form fields produce a focused error summary and associated invalid states.
- Suggestion links select the right category.
- A synthetic enquiry passed through a local Cloudflare Worker and D1, returned a reference, and appeared in the protected inbox.
- An invalid inbox key was rejected; the valid key opened the inbox. A status change saved, and locking removed displayed records.
- News category filtering, search and empty states worked.
- Document search reduced the library to the expected record.
- Site search opened in its dialog and returned an enquiry result for “suggestion”.
- The media lightbox opened and closed.
- Mobile navigation closed with Escape and returned keyboard focus to its button.
- Contact tabs changed the published contact route; Google Maps rendered after an explicit load action.
- No application console errors were observed during these flows.

## Automated checks

`node --test tests/*.test.mjs` passed 15 tests:

1. Durable normalized storage without raw IP storage.
2. Same-request retries and changed-payload conflicts.
3. Invalid input and cross-origin write rejection.
4. The published 5,000-character UTF-8 boundary.
5. Per-keyed-IP rate limiting and expiry.
6. Protected inbox access, filtering and status updates.
7. Asset serving, redirects, browser security headers and HTML 404 handling.
8. Safe failure when the database is unavailable.
9. Generated local route and asset resolution.
10. Unique IDs, image alternatives, main headings and no inline event handlers.
11. Exclusion of the restricted inbox from search and sitemap discovery.
12. Asset packaging rejects hidden files, backups and unlisted pages.
13. A valid autofilled form can submit immediately, without an artificial delay.
14. The Pages build serves every generated route and asset with CSP, correct 404 responses and durable protected enquiries.
15. The Pages build blocks unexpected secrets and stale HTML while excluding private Sites folders.

The Worker artifact validator also passed for the separate private Sites build. It checks bundled routes, the retained Site identity, D1 migration metadata, script hashes and security headers. GitHub CI runs verification on pushes and pull requests; the Cloudflare release workflow builds and tests before deploying changes to `main`.

## Portrait and resource checks

Six formal portraits have a 2048-pixel long edge, with retained originals and a processing manifest. The processing uses interpolation and conservative sharpening; it does not reconstruct faces. The media-kit ZIP passes integrity checks and is rebuilt from the same portrait files and current credits. Article pages provide print styling and a copy-link action.

## Boundaries

The review build stores submissions for the project team and does not deliver email to the Office of the President. The map is a third-party service and loads only on request. Content is a curated snapshot linked to official sources. Reduced-motion behaviour is implemented in CSS and JavaScript; an external accessibility audit and penetration test were not performed.
