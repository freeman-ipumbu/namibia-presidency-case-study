# Verification record

Verification recorded on 30 November 2026 for the [Cloudflare prototype](https://ootp-namibia.pages.dev). The preceding six-photo homepage release published from private source commit `a580747b8ab9757f47c7be71eb28be69e1aa3a30` through successful GitHub Actions run `46455407499`. The newer OpenStreetMap update is published from source `0f071ed4c5f33cfb0861ad3aa4fd09daa74bc8b6` through successful GitHub Actions run `46458977576`, with the targeted checks below.

## Earlier deployed Cloudflare checks

- GitHub Actions successfully built, tested and deployed the private repository to Cloudflare Pages.
- A synthetic enquiry submitted through the public form returned a receipt and was verified in D1.
- The protected inbox API returned HTTP 200 and contained the saved record. The synthetic record was closed after verification.
- Unauthorised inbox access returned HTTP 401.
- Public pages retain prototype labelling and search-engine exclusion; enquiry records remain access-key protected and are not sent to the Office of the President.

## Core-site layout baseline

The following checks record the earlier core-site release. The multimedia update adds the interaction checks below; it does not imply a fresh run of every baseline combination.

- Every one of the 29 routes was opened at 390px and 1440px widths.
- Home, enquiries, contact, Presidency, newsroom and documents were also checked at 320, 390, 768, 1024, 1440 and 1920px widths.
- Core-site release pass: eight page types at 320, 390, 768, 920, 1024, 1440 and 1920px, for 56 combinations. No overflow or broken images were found.
- Tablet navigation switches to the compact menu through 1050px, keeping the brand readable.
- No horizontal page overflow remained. Each route has one main heading. The initially empty source on the hidden media lightbox was removed.
- Desktop and phone views were visually inspected. The enquiry form appears directly after its compact mobile title; input text is at least 16px and category controls use two columns where space allows.
- The constitutional feature was refined to balance two institutional photographs with its text. Its stacked tablet and phone layouts passed checks at 320, 390, 768, 920, 1024, 1440 and 1920px without horizontal overflow. See the [desktop illustration](images/constitutional-desktop.png).

These are viewport tests using the supported browser runtime, not physical-device or all-browser certification.

## Earlier live interaction checks

- Required form fields produce a focused error summary and associated invalid states.
- Suggestion links select the right category.
- A synthetic enquiry passed through a local Cloudflare Worker and D1, returned a reference, and appeared in the protected inbox.
- An invalid inbox key was rejected; the valid key opened the inbox. A status change saved, and locking removed displayed records.
- News category filtering, search and empty states worked.
- Document search reduced the library to the expected record.
- Site search opened in its dialog and returned an enquiry result for “suggestion”.
- The media lightbox opened and closed.
- Mobile navigation closed with Escape and returned keyboard focus to its button.
- Contact tabs changed the published contact route; the earlier map rendered after an explicit load action.
- No application console errors were observed during these flows.

## Previous full multimedia audit

These results describe the published multimedia build before the six-photo homepage expansion. They remain a full-audit baseline rather than a claim that every combination was repeated for the new homepage update.

- The multimedia visual pass recorded 76 actual page/viewport checks across 29 routes, spanning 320, 390, 700, 768, 920, 1024, 1440 and 1920px widths. Every recorded check reported no horizontal overflow, no broken images and one main heading. This is a selected set of 76 checks, not a full route-by-width matrix.
- The earlier four-slide gallery retained the same container height at each tested width of 390, 1024 and 1440px, without horizontal overflow.
- The previous build passed 21 automated tests for both Sites and Cloudflare targets.
- The full media room contains eight photographs and six recordings, including two interviews; the six-record newsroom preview links into that catalogue.
- Media filters, search and empty states were exercised in the browser.
- Photo details exposed their date basis, credit, rights, dimensions, local download and original source. Closing the viewer restored focus to the opening control.
- Video posters remained local until an explicit load action created the privacy-enhanced YouTube player. The Council on Foreign Relations recording played in the browser; closing the viewer removed its iframe.
- Four official social links are retained across the public experience, with platform URLs and verification-source records checked automatically.

See the [media room](images/media-room-desktop.png) and [homepage slideshow](images/home-slideshow-desktop.png) illustrations. These checks do not certify captions, transcripts or continued availability across every external publisher.

## Prior checks for the six-photo homepage release

- Six engagement photographs are paired with six linked photographic thumbnails in a horizontal strip.
- One 6.5-second timer advances the featured photograph and moves its active thumbnail into view, including at loop boundaries and after resize.
- Previous/next, direct thumbnail selection, keyboard controls and touch scrolling remain available. Manual interaction and focus pause automatic rotation until Play is selected; a resting pointer allows rotation to continue.
- Background tabs, an offscreen gallery and an open media dialog suspend rotation. Reduced-motion mode starts paused and does not silently restart after a preference change.
- Homepage Watch & listen now exposes all six recordings. The media-room catalogue remains 14 records: eight photographs and six recordings, including two interviews.
- The combined automated suite passed 23 tests.
- Twelve targeted page/viewport checks covered the homepage at 320, 390, 700, 768, 1024, 1440, 1680 and 1920px, plus the newsroom and media room at 390 and 1440px. Every recorded check reported no horizontal overflow, no broken images and one main heading. Homepage checks also found six photographs, six linked thumbnails and six recordings.
- Eighteen gallery states covered all six slides at 390, 1024 and 1440px. Gallery height remained unchanged within each width, with no horizontal overflow.
- Observed automatic advance changed both the phone's featured photograph and horizontal-strip position while page position and gallery height remained fixed. The desktop feature advanced automatically with stable page position and gallery height.

These 12 targeted checks and 18 gallery states describe the preceding homepage release. The earlier 76-check audit remains a separate baseline.

## OpenStreetMap update

- State House uses OpenStreetMap's official interactive embed, created only after Load is selected. It loaded on desktop and a 390px phone viewport; observed browser zoom advanced from level 15 to 16.
- The embed, larger map, directions and footer location link share the compound midpoint checked against [OSM way 87668568](https://www.openstreetmap.org/way/87668568), version 20: latitude −22.591410, longitude 17.100795. This is a compound location, not a visitor entrance.
- The OSM directions destination resolved to State House, Engelberg Street, Auasblick, Windhoek.
- The controlled browser rejected the native fullscreen request; the correct Open full map fallback displayed. Native expansion, exit and browser Escape are covered by mocked unit tests rather than a successful real-browser fullscreen run. Error handling restores the placeholder and permits retry.
- Map loading accepts the fixed OSM embed origin and path, with validated marker parameters. Attribution links to [OpenStreetMap copyright](https://www.openstreetmap.org/copyright).
- Nine contact-page viewport checks at 320, 390, 700, 768, 920, 1024, 1440, 1680 and 1920px reported no horizontal overflow, no broken images and no map iframe before explicit Load. The map canvas has no drawn-road overlay; its `::before` pseudo-element is absent.
- All 27 combined tests passed, including the four client map tests. These nine map checks are separate from the earlier homepage and full multimedia audits; Cloudflare deployment `70f32579-16ea-4269-9519-f26105bfe72f` succeeded from the same source commit.

![Actual OpenStreetMap with State House marker and attribution](images/openstreetmap-desktop.png)

## Automated checks

The current `node --test tests/*.test.mjs` suite passed all 27 tests:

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
16. Media records provide usable local files, accessible descriptions and safe attribution URLs.
17. Social links use their named platforms and retain source attribution.
18. Rendered media records preserve metadata, accessible controls and searchable deep links.
19. The homepage slideshow exposes manual controls and public pages include the official social links.
20. The media viewer requires a load action, rejects arbitrary embed URLs and stops playback on close or navigation.
21. One 6.5-second timer advances the photograph and horizontal strip through resize and loop boundaries.
22. A resting pointer allows Play to advance; focus and strip interaction pause until explicitly resumed.
23. Background tabs, offscreen galleries, media dialogs and reduced-motion settings suspend the correct rotation state.
24. The real OpenStreetMap iframe loads only on request with a fixed source and browser attributes.
25. Map errors restore the placeholder and allow retry while retaining the larger-map link.
26. Map configuration rejects non-OSM origins, unsafe schemes, alternate paths and arbitrary markers.
27. Mocked native fullscreen follows browser Escape; unsupported or rejected requests retain a usable fallback.

The Worker artifact validator also passed for the separate private Sites build. It checks bundled routes, the retained Site identity, D1 migration metadata, script hashes and security headers. GitHub CI runs verification on pushes and pull requests; the Cloudflare release workflow builds and tests before deploying changes to `main`.

## Portrait and resource checks

Six formal portraits have a 2048-pixel long edge, with retained originals and a processing manifest. The processing uses interpolation and conservative sharpening; it does not reconstruct faces. The media-kit ZIP passes integrity checks and contains 16 files, about 2 MB: portraits, insignia, facts, credits, README, media and official-channel catalogues, and eight media-room photographs. It is rebuilt from the current files and credits; recordings remain with their source publishers. Article pages provide print styling and a copy-link action.

## Boundaries

The review build stores submissions for the project team and does not deliver email to the Office of the President. The map and YouTube player are third-party services that load only on request. Content is a curated snapshot linked to official sources, and the media room is a selected record rather than a complete live archive. Reduced-motion behaviour is implemented in CSS and JavaScript; an external accessibility audit and penetration test were not performed.
