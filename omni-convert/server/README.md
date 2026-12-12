# OmniConvert Conversion API

This is the optional server engine for the GitHub Pages frontend in `../index.html`.

## What it uses

The container bundles multiple open-source conversion engines behind one small API:

- FFmpeg for supported audio/video containers and codecs.
- ImageMagick for supported image formats.
- LibreOffice for many document, spreadsheet and presentation formats.
- Pandoc for supported text and document markup.
- Calibre for supported ebook formats.
- 7-Zip for creating supported archive formats from an uploaded file.
- Inkscape and Assimp for selected vector and 3D formats.
- FontForge for supported font conversions.
- Python handlers for JSON, YAML, CSV, TSV and XML pairs.

The frontend currently lists 353 unique file extensions across 11 categories. The API has a matching extension allowlist; the installed engines each have their own format and codec limitations. This is a broad multi-engine converter, not a guarantee that every format can convert to every other format. An extension in the allowlist is not proof that the current Docker image can decode or encode that file. Some formats are read-only, proprietary, encrypted, damaged, or depend on optional codecs.

## Run locally with Docker

From this directory:

```sh
docker build -t omniconvert-api .
docker run --rm -p 8080:8080 -e ALLOWED_ORIGINS=http://localhost:8000 omniconvert-api
```

Health check: `http://localhost:8080/api/health`

API docs: `http://localhost:8080/api/docs`

## Deploying

Deploy this directory as a Docker service on a host that supports long-running containers and Docker builds. Set the service's root directory to `omni-convert/server` (or point the host at this Dockerfile).

Recommended environment settings:

- `ALLOWED_ORIGINS=https://yeoldmutantcarp.github.io`
- `MAX_UPLOAD_MB=100`
- `CONVERSION_TIMEOUT_SECONDS=180`

After deploying, copy the server's public HTTPS URL into **Engine** in the OmniConvert website.

The frontend posts multipart form data to `POST /api/convert` with fields `file` and `target_format`. The API returns the converted file as an attachment. `GET /api/formats` publishes the server-side catalogue and detected engine binaries.

## Security and limitations

- Input extensions and output extensions are checked against an allowlist.
- Filenames are reduced to safe basenames; conversion tools receive argument arrays, not shell command strings.
- Upload size and process duration are limited.
- Each conversion runs in a temporary directory that is removed after the response.
- Executable and installer formats are rejected as conversion inputs.
- Archive extraction and arbitrary command execution are not exposed by this endpoint.
- Do not expose this service publicly without appropriate hosting-level rate limiting, storage limits, and abuse monitoring.
