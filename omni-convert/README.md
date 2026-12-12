# OmniConvert

A browser-first conversion studio added as a separate page inside the public **Utility-Hub** repository.

## Open the app

When GitHub Pages is enabled for the repository, the app is available at:

https://yeoldmutantcarp.github.io/Utility-Hub/omni-convert/

Source file: `omni-convert/index.html`

## Included tools

- **Files and media:** image format conversion (PNG, JPEG and WebP where the browser supports them), batch image resizing, text-to-file export, text-to-PDF export, GZIP compression/decompression, and basic ZIP archive creation/extraction.
- **Text and data:** case conversion, JSON validation/formatting/minifying/sorting, CSV ↔ JSON, XML ↔ JSON, URL encoding, UTF-8 Base64, HTML entities, Markdown ↔ HTML, JWT payload inspection, Morse code, SHA-256/SHA-384/SHA-512 hashes, regular-expression testing, Data URI conversion, text statistics, and HTML-to-text.
- **Units and science:** length, area, volume, mass, speed, time, data size, pressure, energy, power, frequency, angle, temperature and kitchen measurements.
- **Numbers and maths:** binary/octal/decimal/hex/base-36 conversion, Roman numerals and percentage calculations.
- **Date and time:** Unix timestamps, time-zone comparisons and duration conversion.
- **Colour:** HEX, RGB, HSL and CMYK representations.

## Privacy and operation

The application has no account system and no conversion backend. Inputs are processed locally in the browser. Favourite tools and recently opened tools are stored in the browser's local storage.

The page is a static HTML application with no build step and no required third-party JavaScript dependencies. It can be hosted on GitHub Pages.

## Known format limitations

“Anything to anything” cannot be guaranteed by a browser-only static page: many formats require specialised codecs, fonts, parsers or licensed software. OmniConvert only offers the transformations listed in the interface.

- Image conversion depends on formats decoded and encoded by the current browser. Animated images may be reduced to the browser-decoded frame.
- Text-to-PDF creates a basic searchable document; non-ASCII glyphs are simplified by the built-in PDF writer.
- ZIP creation uses uncompressed/store entries. The built-in ZIP extractor currently supports stored entries and returns the extracted files in a new ZIP.
- GZIP requires browser Compression Streams support.
- The Markdown renderer covers common basic syntax, not the full CommonMark specification.
- XML ↔ JSON is a practical structural conversion, not a lossless round-trip for every XML schema.
- JWT decoding displays the token header and payload only; it does **not** verify signatures or authenticate claims.
- Time-zone conversions use the browser's timezone database. Ambiguous or skipped daylight-saving local times should be checked carefully.

## Updating

Edit `omni-convert/index.html` and commit the change to the repository's `main` branch. GitHub Pages will publish the updated static page after its normal deployment cycle.
