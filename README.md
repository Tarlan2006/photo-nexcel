# Photo for Documents

**A free browser tool that turns a selfie into a photo for a Kazakhstan ID card or a US Green Card (DV) application, and prepares a signature image for eGov. Images never leave the device.**

[Open photo.nexcel.kz](https://photo.nexcel.kz) · [Русская версия](README.ru.md)

![Cover of the service: ID card photo 413 by 531 pixels, Green Card photo 600 by 600 pixels, processed in the browser](public/og-image.png)

The interface is in Russian and Kazakh. The service is not official: the receiving authority decides whether to accept a photo.

## What it does

| Tool | Output |
|---|---|
| ID card photo | JPEG, 413 × 531 px, up to 30 KB, head 70–80% of the height |
| Green Card (DV) photo | JPEG, 600 × 600 px, up to 240 KB, head 50–69% of the height |
| Signature for eGov | Black on white, at least 550 × 124 px, from a photo or drawn on screen |

## How it works

```mermaid
flowchart TD
    A[Selfie or camera] --> B[MediaPipe Face Landmarker<br>finds the face]
    B --> C[Geometry code<br>levels the eyes, sets head size, crops]
    A --> D[MediaPipe segmentation<br>separates person and background]
    D --> C
    C --> E[Checks<br>tilt, turn, eyes, mouth, light, sharpness, background, head size]
    E --> F[JPEG within the size limit]
```

The models find the face and the background. Regular code does the crop, the measurements and the checks. Everything runs in the browser with WebAssembly and Web Workers.

## Design decisions

- **Privacy by architecture.** There is no upload API and no backend. A browser test intercepts all network requests while a photo is processed and confirms that no image data is sent.
- **Models are served from the same site.** The page makes no requests to third-party AI services.
- **Warn, don't promise.** The checks point to likely problems, such as closed eyes or a dark face. They do not claim that a photo will be accepted.
- **File size is searched, not guessed.** The export tries different JPEG quality levels to get the best one under the limit.
- **Rules have sources.** Requirements link to the [Kazakhstan order](https://old.adilet.zan.kz/rus/docs/V2000020192) and the [US State Department page](https://travel.state.gov/content/travel/en/us-visas/visa-information-resources/photos.html).

## Quality

- 116 geometry and JPEG checks and 65 unit tests pass
- Playwright tests cover the photo and signature flows, camera, accessibility, privacy and page addresses
- Mobile Lighthouse scores for the photo page on 18 November 2026: performance 96, accessibility 100, best practices 100, SEO 100. This is a lab test, not a real phone

## Run it

Node.js 20.19+ or 22.12+:

```sh
npm ci
npm run dev
```

`npm test` runs everything. The browser tests also need Chromium (`npx playwright install chromium`) and local test portraits, which are not stored in the repository.

`dev` and `build` download the shared menu from nexcel.kz. To work offline, set `SHARED_NAV_OFFLINE=1`.

## Known limitations

- The top of the head is estimated from face landmarks, so thick hair can affect the crop. The factor has not been calibrated on a set of real selfies yet. The [calibration steps](README.ru.md#калибровка-обрезки) are ready (in Russian).
- Testing used an emulated phone and a virtual camera, not a set of physical devices.
- The Kazakh text has not had a formal review yet.
- HEIC files are not supported. The tool asks for a JPEG or a camera shot instead.

## Built with

React, Vite, Tailwind CSS, MediaPipe, Web Workers, Playwright, Cloudflare Pages

More detail: [deployment](DEPLOY.md), [privacy audit](docs/privacy-audit.md), [release checks](docs/release-readiness.md) (in Russian).
