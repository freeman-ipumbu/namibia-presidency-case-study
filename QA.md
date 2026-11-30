# Verification record

Tested on 30 November 2026 for the private review release.

## Layout coverage

- Every one of the 29 routes was opened at 390px and 1440px widths.
- Home, enquiries, contact, Presidency, newsroom and documents were also checked at 320, 390, 768, 1024, 1440 and 1920px widths.
- Final release pass: eight page types at 320, 390, 768, 920, 1024, 1440 and 1920px, for 56 combinations. No overflow or broken images were found.
- Tablet navigation switches to the compact menu through 1050px, keeping the brand readable.
- No horizontal page overflow remained. Each route has one main heading. The initially empty source on the hidden media lightbox was removed.
- Desktop and phone views were visually inspected. The enquiry form appears directly after its compact mobile title; input text is at least 16px and category controls use two columns where space allows.

These are viewport tests in the supported in-app browser, not physical-device or all-browser certification.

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

`node --test` passed 13 tests:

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

The Worker artifact validator also passed. It checks bundled routes, the retained Site identity, D1 migration metadata, script hashes and security headers. GitHub CI runs the test suite on pushes and pull requests.

## Portrait and resource checks

Six formal portraits have a 2048-pixel long edge, with retained originals and a processing manifest. The processing uses interpolation and conservative sharpening; it does not reconstruct faces. The media-kit ZIP passes integrity checks and is rebuilt from the same portrait files and current credits. Article pages provide print styling and a copy-link action.

## Boundaries

The review build stores submissions for the project team and does not deliver email to the Office of the President. The map is a third-party service and loads only on request. Content is a curated snapshot linked to official sources. Reduced-motion behaviour is implemented in CSS and JavaScript; an external accessibility audit and penetration test were not performed.
