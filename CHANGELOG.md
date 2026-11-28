# Changelog

All notable changes to this project will be documented in this file.

The format is based on Keep a Changelog, and this project uses semantic version tags for releases.

## [0.7.0] - 2026-11-28

### Added

- A `Jump to top` button now sits beside `Clear form` and again under the download manager list, so a long batch can be scrolled back to the form without dragging the page.

### Changed

- Selected files are now uploaded in parallel, up to three at a time, instead of strictly one after another. The API already handled requests independently, so the browser queue was the bottleneck; files beyond the third show `Queued` until a slot frees up, and the status line reports `N of M files done` while the batch runs. Worst-case RAM and `/tmp` use now scales with three concurrent uploads, which the README's upload memory guidance now notes.
- chore(deps): bump renovatebot/github-action from 46.2.5 to 46.3.15 ([#128](https://github.com/djryanj/media-tagger/pull/128))
- chore(deps-dev): bump @vitejs/plugin-react from 6.0.3 to 6.3.0 ([#129](https://github.com/djryanj/media-tagger/pull/129))
- chore(deps): bump docker/login-action from 4.6.0 to 4.8.0 ([#137](https://github.com/djryanj/media-tagger/pull/137))
- chore(deps): bump docker/setup-qemu-action from 4.2.0 to 4.4.0 ([#138](https://github.com/djryanj/media-tagger/pull/138))
- chore(deps-dev): bump eslint-plugin-react-refresh from 0.5.6 to 0.5.8 ([#139](https://github.com/djryanj/media-tagger/pull/139))
- chore(deps-dev): bump vite from 8.2.2 to 8.3.8 ([#140](https://github.com/djryanj/media-tagger/pull/140))
- chore(deps-dev): bump globals from 17.7.0 to 17.13.0 ([#132](https://github.com/djryanj/media-tagger/pull/132))
- chore(deps): bump docker/build-push-action from 7.3.0 to 7.4.0 ([#134](https://github.com/djryanj/media-tagger/pull/134))
- chore(deps): bump docker/setup-buildx-action from 4.3.0 to 4.4.1 ([#135](https://github.com/djryanj/media-tagger/pull/135))
- chore(deps): bump actions/setup-node from 7.0.0 to 7.1.0 ([#136](https://github.com/djryanj/media-tagger/pull/136))
- chore(deps-dev): bump @types/node from 25.6.0 to 26.6.6 ([#131](https://github.com/djryanj/media-tagger/pull/131))
- chore(deps): bump fastify from 5.10.0 to 5.12.3 ([#133](https://github.com/djryanj/media-tagger/pull/133))

## [0.6.2] - 2026-09-08

### Added

- A `Clear form` button beside `Tag all files` resets the whole form to its initial empty state: it drops the selected files, empties the shared and per-file tag inputs, returns to shared tagging mode, restores the default conversion options (GIF-to-MP4 on, PNG-to-JPG off), and clears the download manager, warnings, and errors. [#125](https://github.com/djryanj/media-tagger/issues/125)

### Changed

- chore(deps-dev): bump vitest from 4.1.5 to 5.0.0 ([#120](https://github.com/djryanj/media-tagger/pull/120))
- chore(deps): bump renovatebot/github-action from 46.2.4 to 46.2.5 ([#121](https://github.com/djryanj/media-tagger/pull/121))
- chore(deps): bump react and @types/react ([#122](https://github.com/djryanj/media-tagger/pull/122))
- chore(deps-dev): bump eslint-plugin-react-refresh from 0.5.3 to 0.5.6 ([#123](https://github.com/djryanj/media-tagger/pull/123))
- chore(deps-dev): bump @testing-library/jest-dom from 6.9.1 to 7.0.1 ([#124](https://github.com/djryanj/media-tagger/pull/124))
- chore(deps): bump react and react-dom from 19.2.7 to 19.2.8. Dependabot bumped `react` on its own, which left `react-dom` a patch behind; React 19 requires the two packages to match exactly, so the web test suite failed to start. Both are now pinned to `^19.2.8`.
- Loading a new batch of files now clears the previous form contents instead of carrying them over. The shared tags textarea and per-file tag fields no longer keep stale tags from the last selection, the tagging mode returns to shared, conversion toggles go back to their defaults, and the download manager is emptied, so a fresh selection always starts clean. [#125](https://github.com/djryanj/media-tagger/issues/125)

## [0.6.1] - 2026-08-29

### Fixed

- A download manager row no longer claims a file was downloaded when it was not. Browsers give no completion signal for an automatic blob download, and on mobile those prompts frequently stack up or are dismissed out of sight, so the green row was reporting saves that never happened. A row that finished processing now stays light amber at `Ready to download` and turns light green only once its own download button is tapped, which is the one save the app can observe. The row's download button leads the row until then, the expanded row says the file is not saved yet, and the manager header shows a running `N of M downloaded` count for working through a large batch. A downloaded row's button offers `Download again`. The status strip reports `Tagged ...` for processing and `Downloaded ...` only for a save the user made.

### Removed

- Automatic downloads. Files are now only saved from the download manager, so nothing is lost behind a browser prompt that stacked up or was dismissed unseen, and nothing is downloaded that the user did not ask for. The submit buttons no longer download either, and are renamed accordingly: `Tag all and download` is now `Tag all files`, and the per-file `Tag and download` is now `Tag file`.

## [0.6.0] - Unreleased

### Added

- A download manager replaces the previous list of download buttons. Submitting now fills the list immediately with every queued file instead of adding one row per file as it finishes. Each row is collapsible and carries a thumbnail preview of the source file, a live status (`Queued`, `Converting to MP4...`, `Writing metadata...`, `Downloaded`, `Failed`), and its own download button for when a device delays or blocks the automatic download. GIF-to-MP4 conversion progress now appears in the row for the file being converted. A row turns light green once its file has been downloaded successfully and light red when it failed, with the failure reason inside the expanded row. Expanding a row also shows the saved filename and the tags the server confirmed for that file.
- A live tag preview under every tags input shows exactly which tags a pipe cross-product will produce (for example `big|huge trees` previews as `big trees` and `huge trees`), together with the resulting tag count, before anything is uploaded. The preview uses the same normalization as the server, so what it shows is what gets written.
- Images can now be opened in the zoomable lightbox that previously only handled videos, including the same zoom controls and pinch-to-zoom.
- PNG files can optionally be converted to JPG on the server before metadata is written, mirroring the existing GIF-to-MP4 option. Conversion uses FFmpeg's mjpeg encoder at `-q:v 2` and composites the image over a white background, because JPEG has no alpha channel. The option is off by default, since the conversion is lossy and discards transparency: a toggle appears in shared tagging mode whenever a PNG is selected, and each PNG has a per-file checkbox in individual tagging mode. The server independently re-checks the uploaded bytes, so a file that is not really a PNG is tagged in its original format even if the flag is sent. PNG magic bytes are also detected in the browser, so a `.jpg` that is really a PNG still gets the option.

### Changed

- chore(deps): bump docker/login-action from 4.4.0 to 4.6.0 ([#106](https://github.com/djryanj/media-tagger/pull/106))
- chore(deps): bump renovatebot/github-action from 46.1.21 to 46.2.4 ([#107](https://github.com/djryanj/media-tagger/pull/107))
- chore(deps-dev): bump vite from 8.1.4 to 8.2.2 ([#108](https://github.com/djryanj/media-tagger/pull/108))
- chore(deps-dev): bump jsdom from 29.1.1 to 30.0.1 ([#109](https://github.com/djryanj/media-tagger/pull/109))
- chore(deps-dev): bump eslint from 10.6.0 to 10.9.1 ([#110](https://github.com/djryanj/media-tagger/pull/110))
- chore(deps): bump @fastify/static from 9.3.0 to 10.1.3 ([#111](https://github.com/djryanj/media-tagger/pull/111))
- chore(deps): bump dorny/paths-filter from 4.0.2 to 4.0.3 ([#112](https://github.com/djryanj/media-tagger/pull/112))
- chore(deps): bump docker/setup-buildx-action from 4.2.0 to 4.3.0 ([#113](https://github.com/djryanj/media-tagger/pull/113))
- The separate "Tags applied by the server" block was removed from the form. Confirmed tags are now shown per file inside its download manager row, and the live tag preview covers the pre-submit case.

- chore(deps): bump renovatebot/github-action from 46.1.18 to 46.1.21 ([#98](https://github.com/djryanj/media-tagger/pull/98))
- chore(deps): bump actions/setup-node from 6.4.0 to 7.0.0 ([#99](https://github.com/djryanj/media-tagger/pull/99))
- chore(deps-dev): bump typescript-eslint from 8.62.1 to 8.65.0 ([#100](https://github.com/djryanj/media-tagger/pull/100))
- chore(deps-dev): bump @playwright/test from 1.59.1 to 1.62.0 ([#101](https://github.com/djryanj/media-tagger/pull/101))
- chore(deps): bump fastify from 5.8.5 to 5.10.0 ([#102](https://github.com/djryanj/media-tagger/pull/102))
- chore(deps): bump @fastify/multipart from 10.0.0 to 10.1.0 ([#103](https://github.com/djryanj/media-tagger/pull/103))
- chore(deps): bump actions/checkout from 7.0.0 to 7.0.1 ([#104](https://github.com/djryanj/media-tagger/pull/104))
- chore(deps): bump actions/labeler from 6.2.0 to 7.0.0 ([#105](https://github.com/djryanj/media-tagger/pull/105))

## [0.5.1] - 2026-07-09

### Fixed

- Video previews now auto-play when the lightbox is opened. [#84](https://github.com/djryanj/media-tagger/issues/84)
- Video previews can be zoomed in/out using controls in the lightbox header. [#85](https://github.com/djryanj/media-tagger/issues/85)

- chore(deps-dev): bump @vitejs/plugin-react from 6.0.1 to 6.0.3 ([#91](https://github.com/djryanj/media-tagger/pull/91))
- chore(deps): bump docker/login-action from 4.1.0 to 4.4.0 ([#90](https://github.com/djryanj/media-tagger/pull/90))
- chore(deps): bump actions/labeler from 6.1.0 to 6.2.0 ([#89](https://github.com/djryanj/media-tagger/pull/89))
- chore(deps): bump dorny/paths-filter from 4.0.1 to 4.0.2 ([#88](https://github.com/djryanj/media-tagger/pull/88))
- chore(deps): bump renovatebot/github-action from 46.1.17 to 46.1.18 ([#87](https://github.com/djryanj/media-tagger/pull/87))
- chore(deps-dev): bump vite from 8.1.3 to 8.1.4 ([#93](https://github.com/djryanj/media-tagger/pull/93))
- chore(deps): bump @fastify/static from 9.1.3 to 9.3.0 ([#94](https://github.com/djryanj/media-tagger/pull/94))
- chore(deps): bump @fastify/cors from 11.2.0 to 11.3.0 ([#95](https://github.com/djryanj/media-tagger/pull/95))
- chore(deps): bump docker/setup-buildx-action from 4.0.0 to 4.2.0 ([#75](https://github.com/djryanj/media-tagger/pull/75))
- chore(deps): bump actions/checkout from 6.0.2 to 7.0.0 ([#76](https://github.com/djryanj/media-tagger/pull/76))
- chore(deps): bump docker/setup-qemu-action from 4.1.0 to 4.2.0 ([#77](https://github.com/djryanj/media-tagger/pull/77))
- chore(deps): bump docker/build-push-action from 7.2.0 to 7.3.0 ([#78](https://github.com/djryanj/media-tagger/pull/78))
- chore(deps-dev): bump tsx from 4.21.0 to 4.23.0 ([#79](https://github.com/djryanj/media-tagger/pull/79))
- chore(deps-dev): bump @types/react from 19.2.14 to 19.2.17 ([#80](https://github.com/djryanj/media-tagger/pull/80))
- chore(deps-dev): bump eslint from 10.2.0 to 10.6.0 ([#81](https://github.com/djryanj/media-tagger/pull/81))
- chore(deps-dev): bump vite from 8.1.1 to 8.1.3 ([#82](https://github.com/djryanj/media-tagger/pull/82))
- chore(deps-dev): bump eslint-plugin-react-refresh from 0.5.2 to 0.5.3 ([#83](https://github.com/djryanj/media-tagger/pull/83))
- chore(deps): bump docker/metadata-action from 6.1.0 to 6.2.0 ([#74](https://github.com/djryanj/media-tagger/pull/74))

## [0.5.0] - 2026-06-30

### Changed

- chore(deps): bump docker/build-push-action from 7.1.0 to 7.2.0 ([#69](https://github.com/djryanj/media-tagger/pull/69))
- chore(deps): bump docker/metadata-action from 6.0.0 to 6.1.0 ([#70](https://github.com/djryanj/media-tagger/pull/70))
- chore(deps): bump docker/setup-qemu-action from 4.0.0 to 4.1.0 ([#68](https://github.com/djryanj/media-tagger/pull/68))
- chore(deps-dev): bump vite from 8.0.10 to 8.1.1 ([#67](https://github.com/djryanj/media-tagger/pull/67))
- chore(deps-dev): bump typescript-eslint from 8.59.0 to 8.62.1 ([#65](https://github.com/djryanj/media-tagger/pull/65))
- chore(deps): bump react and react-dom from 19.2.5 to 19.2.7 ([#64](https://github.com/djryanj/media-tagger/pull/64))
- chore(deps): bump renovatebot/github-action from 46.1.12 to 46.1.17 ([#63](https://github.com/djryanj/media-tagger/pull/63))
- chore(deps-dev): bump globals from 17.5.0 to 17.7.0 ([#62](https://github.com/djryanj/media-tagger/pull/62))
- chore(deps): bump actions/labeler from 6.0.1 to 6.1.0 ([#61](https://github.com/djryanj/media-tagger/pull/61))

### Added

- Tapping on videos now allows you to preview them in the browser before submitting for tagging. [#77](https://github.com/djryanj/media-tagger/issues/77)

## [0.4.1] - 2026-05-04

### Fixed

- GIF-to-MP4 conversion now applies to image files that carry GIF magic bytes (`GIF87a` / `GIF89a`) regardless of their file extension or declared MIME type (e.g. a `.jpg` that is actually a GIF). The browser reads the first six bytes of each selected image file to detect the signature, shows the conversion toggle for disguised GIFs, and routes them through the same FFmpeg path. The server independently re-checks the actual file type before converting, so a genuinely non-GIF file is always tagged normally even if the flag is set. [#58](https://github.com/djryanj/media-tagger/issues/58)

## [0.4.0] - 2026-05-04

### Added

- GIF files can now be re-encoded as MP4 on upload using FFmpeg and libx264 (CRF 23, yuv420p, faststart), producing files that are visually indistinguishable from the source GIF at dramatically smaller sizes. Conversion is opt-in per-file in individual tagging mode and globally toggled in shared mode, both defaulting to enabled. A live progress bar tracks encoding frame-by-frame via FFmpeg's `-progress pipe:1` output streamed over Server-Sent Events. Metadata is written to the converted MP4 after encoding. [#55](https://github.com/djryanj/media-tagger/issues/55)

## [0.3.4] - 2026-04-30

### Fixed

- Video (MP4/MOV) previews now render correctly in the file selection list and shared preview mode, even when the browser does not set the MIME type. [#52](https://github.com/djryanj/media-tagger/issues/52)

## [0.3.3] - 2026-04-30

### Fixed

- Fixed a lint error (`react-hooks/set-state-in-effect`) not present before caused by new ESLint rules by scheduling setState in a microtask inside the preview URL effect. This prevents cascading renders and aligns with stricter React Hooks linting in CI. [#45](https://github.com/djryanj/media-tagger/pull/45)

### Changed

- chore(deps): bump renovatebot/github-action from 46.1.10 to 46.1.12 ([#41](https://github.com/djryanj/media-tagger/pull/41))
- chore(deps-dev): bump vite from 8.0.8 to 8.0.10 ([#42](https://github.com/djryanj/media-tagger/pull/42))
- chore(deps-dev): bump vitest from 4.1.4 to 4.1.5 ([#43](https://github.com/djryanj/media-tagger/pull/43))
- chore(deps-dev): bump jsdom from 29.0.2 to 29.1.1 ([#44](https://github.com/djryanj/media-tagger/pull/44))
- chore(deps-dev): bump eslint-plugin-react-hooks from 7.0.1 to 7.1.1 ([#45](https://github.com/djryanj/media-tagger/pull/45))
- chore(deps-dev): bump typescript from 6.0.2 to 6.0.3 ([#46](https://github.com/djryanj/media-tagger/pull/46))
- Tag pipe expansion now supports blank segments, so entries like `large trees|` or `large |trees` expand to both the full and partial tag (e.g., `large`, `large trees`). This works anywhere in the tag string and is covered by new backend and e2e tests. [#47](https://github.com/djryanj/media-tagger/issues/47)

### Fixed

- Long filenames no longer cause horizontal overflow on small mobile viewports (e.g., Galaxy S20 FE). Every container in the grid ancestry chain — from `.app-panel` down through `.field-card`, `.individual-tag-item`, `.shared-preview-item`, `.individual-tag-copy`, `.shared-preview-copy`, `.file-picker-row`, `.individual-tag-actions`, and `.status-strip` — now enforces `min-width: 0` and `overflow: hidden` so that `text-overflow: ellipsis` truncation activates correctly on filename elements. Action buttons with long dynamic labels (e.g., "Paste copied tags from …") are also truncated with ellipsis, and status strip warnings with long filenames soft-wrap instead of pushing the layout wider. [#48](https://github.com/djryanj/media-tagger/issues/48)

### Added

- Overflow containment regression tests that verify the full DOM ancestor chain carries the correct containment classes for long filenames in shared mode, individual mode, download results, status strip warnings, action button labels, and the file-picker summary row. [#48](https://github.com/djryanj/media-tagger/issues/48)

## [0.3.2] - 2026-04-29

### Added

- Shared tagging mode now keeps per-file media previews visible and adds remove controls so files can be dropped from the queue before submission. [#38](https://github.com/djryanj/media-tagger/issues/38)
- Individual tagging mode now supports per-file `Tag and download` actions that process one file, remove it from the queue on success, and notify the user that it will not be included in the later bulk run. [#38](https://github.com/djryanj/media-tagger/issues/38)

### Fixed

- Long filenames in preview cards no longer break the tagging layout, and automated coverage now exercises shared preview removal plus the new per-file tagging workflow. [#38](https://github.com/djryanj/media-tagger/issues/38)

## [0.3.1] - 2026-04-29

### Changed

- Improved the issue 33 tagging workflow with larger mobile-friendly mode buttons and broader individual-tag preview coverage, including MP4 files. [#33](https://github.com/djryanj/media-tagger/issues/33)

### Fixed

- Hardened the issue 33 mobile individual-tag flow by addressing submit-button interaction issues in Playwright coverage and extending automated checks for individual tagging behavior. [#33](https://github.com/djryanj/media-tagger/issues/33)

## [0.3.0] - 2026-04-29

### Added

- Shared and individual tagging modes in the web UI, including per-image previews and copy/paste controls for individual tag inputs. [#33](https://github.com/djryanj/media-tagger/issues/33)

### Changed

- Increased the multi-file upload limit from 10 to 20 files across the app, tests, and documentation. [#33](https://github.com/djryanj/media-tagger/issues/33)

## [0.2.4] - 2026-04-25

### Changed

- chore(deps): bump actions/github-script from 8.0.0 to 9.0.0 ([#20](https://github.com/djryanj/media-tagger/pull/20))
- chore(deps): bump pnpm/action-setup from 5 to 6 ([#21](https://github.com/djryanj/media-tagger/pull/21))
- chore(deps): bump renovatebot/github-action from 46.1.8 to 46.1.10 ([#22](https://github.com/djryanj/media-tagger/pull/22))
- chore(deps): bump docker/build-push-action from 7.0.0 to 7.1.0 ([#23](https://github.com/djryanj/media-tagger/pull/23))
- chore(deps): bump @fastify/static from 9.1.0 to 9.1.3 ([#24](https://github.com/djryanj/media-tagger/pull/24))
- chore(deps): bump fastify from 5.8.4 to 5.8.5 ([#25](https://github.com/djryanj/media-tagger/pull/25))
- chore(deps-dev): bump globals from 17.4.0 to 17.5.0 ([#26](https://github.com/djryanj/media-tagger/pull/26))
- chore(deps-dev): bump typescript-eslint from 8.58.1 to 8.59.0 ([#27](https://github.com/djryanj/media-tagger/pull/27))
- chore(deps-dev): bump @types/node from 25.5.2 to 25.6.0 ([#28](https://github.com/djryanj/media-tagger/pull/28))
- chore(deps): bump actions/setup-node from 6.3.0 to 6.4.0 ([#29](https://github.com/djryanj/media-tagger/pull/29))

### Added

- Tag input now supports pipe `|` expansion: entering e.g. `big|huge trees` applies both `big trees` and `huge trees` as tags, and this works for any position or combination in the tag string. [#30](https://github.com/djryanj/media-tagger/issues/30)
- The UI now displays a confirmation of the tags actually applied by the server, as chips below the submit button, only after upload completes. [#30](https://github.com/djryanj/media-tagger/issues/30)

### Fixed

- Download result filenames and "Saves as" fields now gracefully handle long names with ellipsis and tooltips, preventing layout breakage. [#30](https://github.com/djryanj/media-tagger/issues/30)

## [0.2.3] - 2026-04-11

### Fixed

- Production container images now install `ffmpeg` alongside ExifTool, and Docker validation smoke-tests the built image for both binaries so MP4 and MOV remux fallback does not fail at runtime.

## [0.2.2] - 2026-04-10

### Fixed

- MP4 and MOV tagging now retry on a normalized copy of the video container when malformed metadata atoms prevent the first ExifTool write from persisting. The retry lets ExifTool create its preferred QuickTime and XMP comment or description tags, then verifies the payload across the concrete locations ExifTool may choose. [#13](https://github.com/djryanj/media-tagger/issues/13)

## [0.2.1] - 2026-04-10

### Added

- Server build metadata reporting so the running version and git hash are exposed in startup logs, propagated through containerized builds, and shown in the web UI for easier deployment verification. [#11](https://github.com/djryanj/media-tagger/issues/11)

### Fixed

- MP4 and MOV tagging requests no longer fail when ExifTool reports a recoverable `[minor]` QuickTime metadata warning but the metadata write and readback verification still succeed. [#13](https://github.com/djryanj/media-tagger/issues/13)

## [0.2.0] - 2026-04-09

### Added

- Frontend overwrite warning plus a persistent processed-files list with manual download buttons for each tagged result.
- Runtime upload configuration through `MEDIA_TAGGER_MAX_UPLOAD_BYTES` and `MEDIA_TAGGER_IN_MEMORY_UPLOAD_LIMIT_BYTES`, exposed to the web app via `GET /api/config`.
- Hybrid upload handling that buffers smaller files in memory, stages larger files on disk, and uses the client-reported `fileSize` as an early routing hint.
- Expanded automated coverage for media type resolution, runtime config parsing, upload buffering decisions, updated web behavior, and mobile Firefox Playwright runs.
- A `mobile-firefox` Playwright project and Makefile support for installing Chromium and Firefox browsers together or targeting a specific Playwright project.

### Changed

- Simplified the canonical metadata payload to `tags:<csv list of tags>` by removing the semicolon toggle from the UI, API contract, tests, and documentation.
- Hardened media type resolution to prefer detected file bytes over incorrect filename extensions or reported MIME types, while preserving the original media data and renaming downloads when needed.
- Improved upload and deployment guidance across the UI, README, Compose, Kubernetes, and contributor instructions so RAM, `/tmp`, and upload-cap behavior stay aligned.
- chore(deps-dev): bump vite from 8.0.7 to 8.0.8 [#8](https://github.com/djryanj/media-tagger/pull/8)
- chore(deps-dev): bump vitest from 4.1.3 to 4.1.4 [#7](https://github.com/djryanj/media-tagger/pull/7)
- chore(deps): bump pnpm/action-setup from 4 to 5 [#5](https://github.com/djryanj/media-tagger/pull/5)
- chore(deps-dev): bump @eslint/js from 9.39.4 to 10.0.1 [#4](https://github.com/djryanj/media-tagger/pull/4)
- chore(deps-dev): bump eslint from 9.39.4 to 10.2.0 [#3](https://github.com/djryanj/media-tagger/pull/3)

### Fixed

- False-positive type mismatch handling for common aliases including MOV and QuickTime, JPEG variants, legacy PNG MIME values, and MP4 MIME aliases.
- Mobile multi-file download recovery by keeping processed files available for manual re-download when automatic browser downloads are delayed or blocked.
- Small-file byte formatting in the web upload limit copy so KB and byte-sized limits display accurately.
- Monorepo ESLint parser and VS Code working-directory issues that caused noisy editor warnings in the API and web packages.

## [0.1.0] - 2026-04-09

### Added

- Initial pnpm workspace with `apps/api` and `apps/web` packages.
- Fastify upload API that normalizes tags, writes canonical metadata payloads, and returns the updated media file.
- React and Vite single-screen web flow for upload, tagging, semicolon control, and browser download.
- Multi-file web flow for applying one tag set to up to 10 files and downloading each result individually.
- exiftool-backed metadata verification for supported formats: JPG, JPEG, PNG, WebP, GIF, MP4, and MOV.
- Root Makefile workflows for install, development, verification, and targeted app commands.
- Runtime Docker image, Docker Compose example, and Kubernetes manifests including a Traefik ingress example.
- GitHub Actions CI and release workflows for lint, typecheck, test, Playwright, Docker validation, and image publishing.
- Initial web unit tests with Vitest and end-to-end coverage with Playwright.
