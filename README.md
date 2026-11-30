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
- A four-photograph homepage slideshow with pause, manual selection, keyboard controls and reduced-motion behaviour.
- A homepage “Watch & listen” selection, a six-record newsroom preview and a searchable media room with 14 records: eight photographs and six recordings, including two interviews.
- Photo details with dates, credits, rights, dimensions, downloads and original-source links; recording details identify the publisher and keep playback with its source.
- Local video posters and click-to-load YouTube playback through the privacy-enhanced embed domain.
- Direct links to the Presidency’s official Facebook, X, Instagram and YouTube channels.
- A searchable document library and a downloadable review media kit with 16 files, about 2 MB, including eight source-credited photographs and machine-readable source catalogues.
- Breadcrumbs, printable official-record pages and copyable record links.
- A prominent enquiry and suggestion form with real server validation and a receipt reference.
- A map that loads on request, alongside the published address and contact routes.
- A private, access-protected review inbox for evaluating submissions.
- Responsive navigation, keyboard support and reduced-motion behaviour.

![Presidential heritage](images/heritage-desktop.png)

![Enquiry experience](images/enquiries-desktop.png)

<img src="images/enquiries-mobile.png" width="390" alt="The enquiry form at a 390 pixel phone width">

![Homepage photograph slideshow with source credits and manual controls](images/home-slideshow-desktop.png)

![Searchable media room with photographs, recordings and interviews](images/media-room-desktop.png)

## Engineering choices

Pages are generated as lightweight HTML, with self-hosted fonts and optimized WebP photography. Cloudflare Pages serves the public prototype, with a Worker handling security headers and enquiry requests; D1 stores accepted submissions. The review inbox requires a separate secret and keeps it in memory only. GitHub Actions builds, tests and deploys the committed source from the private repository.

Server validation, request size limits, origin checks, prepared database statements, idempotency and rate limits protect the submission flow. Security headers restrict browser capabilities and script sources. Submitted text is rendered through DOM text nodes.

The review build saves messages for the project team. It does not send them to the Office of the President or make a booking.

The media catalogue separates event dates, publication dates and source-check dates. Video posters load locally; the YouTube player is created only after an explicit load action and removed when the viewer closes. The page also offers an original-source link. These choices keep attribution visible and avoid loading a third-party player as visitors browse.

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

The current update passed 21 automated tests for both hosting targets. A final visual pass recorded 76 page/viewport checks across 29 routes with no horizontal overflow or broken images. All four slideshow states retained stable container heights at 390, 1024 and 1440px. Media filters, search, empty states, photo metadata, focus return and player removal were checked in the browser, and the Council on Foreign Relations recording played successfully. The core-site checks also verified live enquiry storage, protected inbox access and rejection of unauthorised access.

See [QA.md](QA.md) for the completed layout, interaction and backend checks, including their limits. These checks support the public prototype; production governance and an official domain remain separate launch decisions.

## Credits and reuse

Design and implementation: **SolarSpin Technologies**. Photographs and the national insignia retain their original attribution and terms; see [CREDITS.md](CREDITS.md). This repository does not grant a license to government marks, third-party photographs or the private application source.

Contact the project team through the GitHub profile of [Freeman Ipumbu](https://github.com/freeman-ipumbu).
