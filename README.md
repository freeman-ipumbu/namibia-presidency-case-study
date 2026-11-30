# A modern public gateway to Namibia’s Presidency

**A SolarSpin Technologies design and engineering case study.**

An original website concept for the Office of the President of the Republic of Namibia, developed in November 2026. The design brings presidential leadership, official statements, national priorities and public contact into one clear information system.

**[Explore the public prototype](https://ootp-namibia.pages.dev)**

This repository documents the project. The prototype is not an official government website or an announcement of appointment, endorsement or an official launch. Application source remains in a separate private repository, and the review inbox requires a private access key.

![Desktop homepage](images/home-desktop.png)

## The brief

Create a complete, distinctive presidential website with a serious institutional identity, intuitive navigation and useful public access. The visual direction needed to feel alive through composition, photography and measured motion, while keeping official information readable.

## The design

The Presidency is presented as a living public record. Authentic institutional photography is paired with an editorial serif, precise navigation, dated news records and clear routes to documents and contact information. Layered covers and architectural details give each section a purpose; content remains the main focus.

The type system uses self-hosted **Newsreader** and **IBM Plex Sans**. Deep blue, restrained red, gold and cool mineral tones draw on national identity without turning the website into a campaign or a travel showcase.

Verified formal portraits share a consistent frame, controlled crop and matching captions. Six portraits were carefully upscaled and sharpened to a 2048-pixel long edge using pixel-based processing, with no generative facial reconstruction. The heritage gallery brings Namibia’s former presidents into the same visual system, while current roles are checked against recent official records.

The constitutional feature balances two institutional photographs with the Office’s mandate. The composition stacks cleanly on tablets and phones.

![Constitutional feature with balanced institutional photography](images/constitutional-desktop.png)

## The experience

- Leadership profiles, institutional responsibilities and presidential heritage.
- A cohesive portrait gallery spanning Namibia’s presidential history.
- The four NDP6 pillars, with links to the official policy document.
- A dated newsroom, category filters, local search and individual record pages.
- A six-photograph homepage slideshow linked to a horizontal strip of six photographic thumbnails. A shared 6.5-second cycle advances the feature and its active thumbnail.
- Pause/Play, manual selection, keyboard navigation and a touch-scrollable thumbnail strip, with reduced-motion and visibility safeguards.
- All six recordings in the homepage “Watch & listen” section, a six-record newsroom preview and a searchable media room with 14 records: eight photographs and six recordings, including two interviews.
- Photo details with dates, credits, rights, dimensions, downloads and original-source links; recording details identify the publisher and keep playback with its source.
- Local video posters and click-to-load YouTube playback through the privacy-enhanced embed domain.
- Direct links to the Presidency’s official Facebook, X, Instagram and YouTube channels.
- A searchable document library and a downloadable review media kit with 16 files, about 2 MB, including eight source-credited photographs and machine-readable source catalogues.
- Breadcrumbs, printable official-record pages and copyable record links.
- A prominent enquiry and suggestion form with real server validation and a receipt reference.
- A real OpenStreetMap that loads on request, with interactive pan/zoom, fullscreen controls, an Open full map fallback and OSM directions to State House.
- A private, access-protected review inbox for evaluating submissions.
- Responsive navigation, keyboard support and reduced-motion behaviour.

![Presidential heritage](images/heritage-desktop.png)

![Enquiry experience](images/enquiries-desktop.png)

<img src="images/enquiries-mobile.png" width="390" alt="The enquiry form at a 390 pixel phone width">

![Homepage photograph slideshow with source credits and manual controls](images/home-slideshow-desktop.png)

![Searchable media room with photographs, recordings and interviews](images/media-room-desktop.png)

![Interactive OpenStreetMap showing the State House compound with visible map attribution](images/openstreetmap-desktop.png)

## Engineering choices

Pages are generated as lightweight HTML, with self-hosted fonts and optimized WebP photography. Cloudflare Pages serves the public prototype, with a Worker handling security headers and enquiry requests; D1 stores accepted submissions. The review inbox requires a separate secret and keeps it in memory only. GitHub Actions builds, tests and deploys the committed source from the private repository.

Server validation, request size limits, origin checks, prepared database statements, idempotency and rate limits protect the submission flow. Security headers restrict browser capabilities and script sources. Submitted text is rendered through DOM text nodes.

The review build saves messages for the project team. It does not send them to the Office of the President or make a booking.

The media catalogue separates event dates, publication dates and source-check dates. Video posters load locally; the YouTube player is created only after an explicit load action and removed when the viewer closes. The page also offers an original-source link. These choices keep attribution visible and avoid loading a third-party player as visitors browse.

The photo feature and thumbnail strip share one rotation timer. Automatic advance continues with a pointer resting over the gallery; focus, manual navigation and thumbnail-strip interaction pause it until the visitor chooses Play. Rotation also suspends while the page is in the background, the gallery is offscreen or a media dialog is open. Reduced-motion mode starts paused and keeps every manual control available.

The contact map uses OpenStreetMap's own interactive embed after the visitor chooses Load. Its marker, larger-map destination, directions and footer location link share the same State House compound centre, checked against [OSM way 87668568](https://www.openstreetmap.org/way/87668568), version 20. The marker identifies the compound rather than a visitor entrance. Map attribution links to [OpenStreetMap contributors and copyright terms](https://www.openstreetmap.org/copyright).

```mermaid
flowchart LR
  V[Visitor] --> W[Website and Worker]
  W --> S[Server validation]
  S --> D[(D1 enquiry records)]
  R[Authorized reviewer] --> A[Protected review API]
  A --> D
```

## Research

The information architecture was informed by official presidential websites, including [Élysée](https://www.elysee.fr/en/), [Finland](https://www.presidentti.fi/en/home/), [Ireland](https://president.ie/en), [Singapore Istana](https://www.istana.gov.sg/), [Ghana](https://presidency.gov.gh/) and [South Africa](https://www.presidency.gov.za/). Useful patterns included date-led archives, constitutional context, searchable media records and direct public contact routes.

Namibian facts and records were checked against the [Office of the President](https://op.gov.na/). The content is a curated snapshot, with links to original sources. It is not a live government feed.

Official social destinations are [Facebook — NamibianPresidency](https://www.facebook.com/NamibianPresidency/), [X — NamPresidency](https://x.com/NamPresidency), [Instagram — namibianpresidency](https://www.instagram.com/namibianpresidency/) and [YouTube — @NamibianPresidency](https://www.youtube.com/@NamibianPresidency). The website links to these channels; it does not duplicate a live social feed.

## Validation

The current map update passed all 27 tests, including four client tests for deferred loading, retry, configuration validation and fullscreen behaviour. Nine contact-page checks from 320 to 1920px reported no overflow, no broken images and no map iframe before Load. The real map loaded on desktop and a 390px phone viewport; browser zoom advanced from level 15 to 16, and OSM directions resolved to State House, Engelberg Street, Auasblick, Windhoek.

The controlled browser rejected native fullscreen, and the Open full map fallback displayed correctly. Native expansion, exit and Escape handling are covered by mocked unit tests. The map update is published through GitHub Actions from the private source repository.

The preceding six-photo update passed 23 automated tests, including synchronized feature/thumbnail advance, loop and resize behaviour, pointer/focus interaction and suspension safeguards. Twelve targeted page/viewport checks covered the homepage at 320, 390, 700, 768, 1024, 1440, 1680 and 1920px, plus the newsroom and media room at 390 and 1440px. Every check reported no horizontal overflow, no broken images and one main heading.

All six photographs were checked at 390, 1024 and 1440px, for 18 stable-height states without overflow. Browser observations confirmed automatic photograph and horizontal-strip movement on a phone while page position and gallery height stayed fixed; the desktop feature also advanced without moving the page.

The previous full multimedia audit recorded 76 page/viewport checks across 29 routes with no horizontal overflow or broken images. Those results are retained as a baseline for the expanded homepage. Earlier browser checks also verified media filters, search, empty states, photo metadata, focus return, player removal and Council on Foreign Relations playback. Core-site checks verified live enquiry storage, protected inbox access and rejection of unauthorised access.

See [QA.md](QA.md) for the completed layout, interaction and backend checks, including their limits. These checks support the public prototype; production governance and an official domain remain separate launch decisions.

## Credits and reuse

Design and implementation: **SolarSpin Technologies**. Photographs and the national insignia retain their original attribution and terms; see [CREDITS.md](CREDITS.md). This repository does not grant a license to government marks, third-party photographs or the private application source.

Contact the project team through the GitHub profile of [Freeman Ipumbu](https://github.com/freeman-ipumbu).
