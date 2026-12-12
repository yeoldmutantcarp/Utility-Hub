# OmniConvert — Universal File Converter

The public GitHub Pages front end is a Convertio-style file-conversion workspace with a separate page for specialist utilities.

## Open the app

- Main converter: https://yeoldmutantcarp.github.io/Utility-Hub/omni-convert/
- Specialist tools: https://yeoldmutantcarp.github.io/Utility-Hub/omni-convert/tools.html
- Front-end source: `omni-convert/index.html`
- Optional conversion API: `omni-convert/server/`

## Format catalogue

The format picker currently lists **353 unique file extensions** in 11 groups: images, audio, video, documents, spreadsheets, presentations, ebooks, archives, fonts, vectors/CAD, and data/code.

A format appearing in the catalogue does not mean every input/output pair is supported. Format support depends on the conversion engine installed, whether it can read the input, whether it can write the output, and whether the particular codecs/features are compatible.

## Browser conversions

The static GitHub Pages page can convert a limited set of image and text formats locally in the browser. It supports multiple file selection, drag-and-drop, an output-format picker, a queue, and per-file downloads.

## Optional broad conversion engine

The FastAPI and Docker source lives in `omni-convert/server/`. It is designed to connect open-source engines for supported media, image, office-document, ebook, archive, vector/3D, and structured-data conversions.

The API source is committed but is **not automatically hosted by GitHub Pages**. It must be built and deployed as a separate Docker service. Until a public API server is deployed and its URL is saved in the website's **Engine** settings, conversions outside the built-in browser subset will show an error rather than pretend to have succeeded.

### API endpoints

- `GET /api/health` — service and installed-engine status
- `GET /api/formats` — format groups and available engines
- `POST /api/convert` — multipart fields `file` and `target_format`

See [server setup](server/README.md) for local Docker instructions and deployment configuration.

## Important limitations

- “All formats” and “every possible conversion pair” are not technically achievable as a universal guarantee. Proprietary, encrypted, damaged, uncommon, and codec-specific formats may need software or components not present in the server image.
- Some formats are readable but not writable; some conversions are lossy; conversion results may not preserve all metadata, animation, colour profiles, formulas, or layout.
- ZIP/archive creation and extraction are not a universal archive conversion system.
- Executable/installer files are not accepted as conversion inputs by the API.
- The backend has upload-size and time limits. Public deployment should add rate limiting, resource controls, and monitoring.
- The server image includes several substantial open-source conversion tools. Build and test it on the intended hosting platform before relying on it for public traffic.

## Updating

Commit front-end changes to `omni-convert/index.html`. Update the API independently in `omni-convert/server/`.
