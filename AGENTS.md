# TgMediaToMatrix Project Guidelines

This file contains development rules and architectural guidelines for AI agents working on the **TgMediaToMatrix** project.

---

## 1. Code Style & Architecture

### Asynchronous Operations
- Always use asynchronous coding practices with Python's standard `asyncio` library.
- Avoid blocking I/O calls. Use appropriate async methods from `Telethon` and `matrix-nio`.
- Offload CPU-bound, image/video-processing, or blocking synchronous function calls (like PIL image open/probe/resize or PyAV video frame extraction) to background threads using `asyncio.to_thread` or a thread pool executor to prevent stalling the main event loop.

### Matrix Integration
- Prefer `matrix-nio` native library functions over custom HTTP requests.
- Use `matrix_client.upload()` with in-memory `io.BytesIO` streams rather than writing media to disk or utilizing external libraries (e.g., `httpx`) unless specifically requested.
- Maintain a single, globally-reused `AsyncClient` instance for room communication and media uploads. Ensure it is closed gracefully when the main program stops.
- Interactive Matrix commands (`!tmmb`) must be authorized strictly against `ADMIN_MATRIX_USER_ID` (with optional non-admin `stop`/`disable` permissions if `ALLOW_NON_ADMIN_STOP` is set) and ignore historical events received prior to startup.
- Image/video enablement is per destination room (`state.room_toggles`). A command without the trailing `all` may only touch the room it was sent in; every `all` variant is reserved for the admin, and `status all` (which lists the room IDs on purpose) is admin-only for that reason. Without an override a room follows `ENABLE_IMAGES` / `ENABLE_VIDEOS`, so a restart returns to the environment defaults.
- Classify Matrix sync errors by the errcode in `response.status_code` (nio puts the errcode there, never the HTTP status) and by `response.transport_response.status`; never by searching the readable `message`. Token rejections (`M_UNKNOWN_TOKEN`, `M_MISSING_TOKEN`, soft logout, HTTP 401) stop the sync supervisor for good. `M_LIMIT_EXCEEDED`/429 is left to nio's own retry. Every other sync error must stop `sync_forever()` so `bridge.matrix_sync_loop()` restarts it with backoff: nio re-polls immediately after an error response, so returning without stopping hot-loops the homeserver. Test with real `SyncError.from_dict()` objects.
- Every room send goes through `state.ROOM_SEND_LOCK` (use `matrix_io.send_matrix_media_event`, `post_media_sequence`, `send_matrix_notice` or `send_matrix_reaction`; never call `room_send` directly). The parts of a split video are uploaded first and then posted in one `post_media_sequence()` call, so they stay contiguous in every room; if any part upload fails, no part is posted. Never upload while holding the lock. Ordering between other media (albums vs. standalone items) is intentionally not guaranteed.
- Toggle confirmations and admin-only refusals are sent as `m.reaction` annotations (`✅` / `🚫`) on the command message (free of room IDs and room counts); `help`, `status [all]` and syntax/usage errors are posted as notices, and only `status all` names rooms (and only for the admin).

---

## 2. Configuration & Validation

### Startup Verification
- Any configuration loaded from environment variables (e.g., `TG_API_ID`, `TG_CHANNELS`, `MATRIX_ROOM_IDS` / `MATRIX_ROOM_ID`) must be validated at script startup.
- Do not let the program fail silently or with unclear tracebacks later in the process. Raise descriptive exceptions if any required variables are missing or empty.
- Ensure that comma-separated values (like `TG_CHANNELS`) are correctly stripped of extra spaces, and empty elements (such as trailing commas) are ignored.
- `LLAMAGUARD_CHECKS` / `LLAMAGUARD_REQUIRE_CHECKS` entries must be `S1`–`S14` (`config.parse_category_list()`); anything else stops startup. `config.LLAMAGUARD_CATEGORIES` is the single definition of the valid categories and is shared with `safety.parse_classification()`.

### Session Persistence
- The Telethon session file must be stored under the `session/` folder.
- Ensure that the local `session_data` directory (which holds these sessions) is mounted inside the Docker container to prevent the need for re-authentication when restarting.
- Do not commit any Telethon session files to version control.

---

## 3. Logging & Error Handling

- Implement consistent and context-aware logging. Always prefix log entries with the source chat username or ID (e.g. `[{source_chat}]`).
- Handle errors in media download and upload gracefully. If an individual file in an album fails to download or upload, log it clearly but do not allow it to crash the process or prevent other media items in the album from being processed.

---

## 4. Content Moderation & Media Processing

### Deduplication Marks
- The Telegram media ID is marked before the download and the content hash right after it, not after delivery, so a repost arriving mid-processing is suppressed.
- Every technical failure path must release the marks set so far, so a repost can be retried: a failed download unmarks the media ID (the hash is not set yet); every later failure (safety classification `UNAVAILABLE`, split/compress failure, upload or delivery failure) calls `release_dedup_marks()`. Deliberate policy blocks (`BLOCKED`) keep the marks.
- A media ID skipped at the content-hash check is tied to that hash with `media_deduplicator.add_alias()`. Releasing the hash releases its aliases; a hash that stays marked keeps them, so reposts are still suppressed before downloading.

### In-Memory Operations
- Video frame extraction (for content safety moderation) must be done entirely in-memory (e.g. using `av` and `PIL`). Never write extracted frames or intermediate video clips to disk.

### Fail-Closed Design
- When content moderation is configured/enabled, any processing error, frame extraction failure, or external API communication failure MUST result in a fail-closed response (i.e., block the media from being forwarded). Unmoderated content must never be allowed to pass.
- The classifier response must be understood completely before any policy is applied (`safety.parse_classification()`). `unsafe` without a category, a category outside `S1`–`S14`, or any token that cannot be read is a technical failure (`UNAVAILABLE`), never an empty or partial category list. Silently dropping a token would make a blocked category look unconfigured and let the media pass.

### Filter Adherence
- Fully respect user-configured safety categories in `LLAMAGUARD_CHECKS`. If the content is classified as unsafe but none of the violated categories overlap with the user's configured important checks, the media must be permitted to pass.
- Policy semantics (confirmed by the maintainer; keep them):
  - `LLAMAGUARD_CHECKS` blocks when any listed category is flagged; for a video, one flagged frame blocks it.
  - `LLAMAGUARD_REQUIRE_CHECKS` forwards only when at least one required category is flagged; for a video, one matching frame is enough. Safe media is blocked.
  - When both are set, the block list wins.
  - When both are empty, any `unsafe` result blocks and only `safe` media is forwarded ("block all violations" default).

### Media Thumbnailing
- Image thumbnails must be generated dynamically in-memory from full-sized media bytes using Pillow rather than making redundant network requests to Telegram.
- Check if the original image is already smaller than the max thumbnail bounds (e.g. 800x800) and return early with the original bytes to avoid unnecessary re-encoding.

### Video Splitting & RAM-Disk Processing
- When handling oversized videos that exceed Matrix homeserver limits, prioritize lossless stream-copy splitting (`-c copy`) over re-encoding to minimize CPU and RAM consumption on low-power devices like Raspberry Pi 4.
- Because FFmpeg requires seekable filesystem paths to write MP4 `moov` index headers and multi-file segments, video splitting operations must use `/dev/shm` (Linux tmpfs RAM disk) rather than physical disk or microSD storage. Ensure temporary chunk directories are deleted immediately in `finally` blocks.
- No split part above `MAX_MEDIA_SIZE_BYTES` may ever be posted. `media.split_video_lossless()` checks part sizes right after ffmpeg, before reading, probing or thumbnailing the parts, retries once with a segment time scaled by the overshoot, and otherwise returns `[]`, so `OVERSIZED_VIDEO_FALLBACK_COMPRESS` decides between compression and skipping.
- Compression output is bounded by `media.compression_scale_filter()`: height to `VIDEO_COMPRESSION_MAX_HEIGHT`, width to the matching 16:9 width, aspect ratio kept, never upscaled, dimensions even (libx264 rejects odd widths).
- Each split part previews itself: `media.extract_video_thumbnail()` samples a frame in-memory from a little past the middle of that part (a seek lands on the preceding keyframe, then decoding closes the distance) and `handler.process_and_upload_media` uploads one thumbnail per part, computing the part's Blurhash from that same frame. Never hardcode the primary document's thumbnail onto every part. If extraction or the per-part upload fails, fall back to the primary document's Telegram thumbnail instead of sending the part without one.

### Forum Topics
- Resolve a message's topic only through `handler.resolve_topic_id()`. With `forum_topic` set, `reply_to_top_id` is the topic and `reply_to_msg_id` only the fallback (it is the replied-to message for replies, possibly in another chat); never use `reply_to_msg_id` alone. A message without a forum header belongs to the General topic (`1`), but only when the chat is a forum (`chat.forum`); ordinary channels get no topic.
- `event.chat` can be `None` when Telethon has not cached the entity; load it with `event.get_chat()` before filtering, or username filters and the General topic cannot be resolved.

### Alternate Renditions for Oversized Videos
- Before a video is skipped for exceeding `OVERSIZED_VIDEO_MAX_INPUT_BYTES`, prefer one of Telegram's renditions from `MessageMediaDocument.alt_documents` when `PREFER_ALTERNATE_RENDITION` is enabled: the highest resolution that fits `MAX_MEDIA_SIZE_BYTES` is sent as-is, otherwise the highest that fits the ceiling goes through `OVERSIZED_VIDEO_ACTION`. Selection lives in `media.select_alternate_rendition()`; never select a document that `media.is_rendition_document()` rejects — those are preview/scrub clips of a few dozen KB.
- A rendition is a Telegram transcode, not the original upload. Never describe it as lossless, and keep the `-c copy` and RAM-disk rules for the processing path.
- The pre-download deduplication key must always come from the **primary** document (`media.get_telegram_media_id()` reads `message.document`). Deriving it from the selected rendition would break duplicate suppression silently: the same repost would produce a different key depending on which rendition was chosen.
- `MIN_IMAGE_SIZE_KB` / `MIN_VIDEO_SIZE_KB` describe the **original** Telegram upload (`message.file.size`), not the file that is finally downloaded or sent. They decide whether the content is worth forwarding; a selected rendition, a compressed version or split parts can be smaller and are still forwarded. Do not re-check the minimum against a rendition (decided by the maintainer in #55).

### Dependency Isolation
- Isolate the imports of optional binary/C-bound packages (like `av` and `PIL`) inside the functions that use them, catching `ImportError` gracefully, to keep the main service core runnable even if those specific packages are not present.

---

## 5. Deployment, Containerization & CI/CD

### Python Base Image & Architecture Support
- The base image is pinned by its multi-arch index digest on the **3.13 line** (`python:3.13-slim@sha256:…`). Patch-level digest bumps are routine; a Python **series** jump (3.14, 3.15, …) is a deliberate change that moves the `Dockerfile` and the `ci.yml` test version together and must be backed by a real test run on the new series. Dependabot ignores series jumps on purpose (`.github/dependabot.yml`).
- Stay on a stable production Python release so pre-compiled `linux/arm64` binary wheels are readily available on PyPI. Avoid pre-release Python versions that force expensive C/Rust source compilation during builds on ARM devices.
- Container builds must be multi-architecture (`linux/amd64` and `linux/arm64`) to run natively on both servers and Raspberry Pi 4.

### Image Tagging & Release Workflow
- Automated container builds via GitHub Actions should trigger on pushes to `main` and tag images with `:main` (`ghcr.io/benjamin-aicheler/tgmediatomatrix:main`).
- Production `docker-compose.yml` should reference the published `:main` image directly (without `build: .`) so target devices like Raspberry Pi pull the prebuilt image instead of building locally.

### Resource Allocation
- Always configure adequate shared memory (`shm_size: 1g`) in Docker Compose to ensure in-memory video segmenting in `/dev/shm` does not encounter "No space left on device" errors.

---

## 6. Dependencies & Checks

### Locked requirements
- `requirements.in` and `requirements-dev.in` hold the direct dependencies and are the only requirement files edited by hand.
- `requirements.txt` and `requirements-dev.txt` are generated locks: every transitive package is pinned there. **Never edit them by hand** — regenerate instead:
  ```bash
  uv pip compile requirements.in      --python-version 3.13 -o requirements.txt
  uv pip compile requirements-dev.in  --python-version 3.13 -o requirements-dev.txt
  ```
- Adding a dependency means: add it to the `.in` file, regenerate, commit the `.in` and the lock together. A new runtime dependency must have `linux/arm64` wheels, otherwise the multi-arch build starts compiling from source.
- Dependabot maintains the pins (transitives included) and the CI actions weekly. Never hand-edit a pin to fix a Dependabot PR — regenerate the lock so the `.in` stays the source of truth.

### Before proposing a change
- `ruff check --extend-select B,LOG,BLE` must pass; that is exactly what CI runs.
- `pytest` must pass. The suite needs no external network (one sync test uses a loopback server on 127.0.0.1) and no ffmpeg; the tests that need a real ffmpeg skip themselves without it.
- The `docker` CI job builds the image and asserts the runtime UID is `10001`. A change that breaks the unprivileged user or the ownership of `/app/session` is a blocker.
