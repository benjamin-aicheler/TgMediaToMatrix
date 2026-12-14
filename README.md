# TgMediaToMatrix

<p>
  <img src="https://img.shields.io/badge/AI-Assisted-blue" alt="AI Assisted" />
  <a href="./LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue.svg" alt="License: MIT" /></a>
  <a href="https://github.com/benjamin-aicheler/TgMediaToMatrix/actions"><img src="https://img.shields.io/github/actions/workflow/status/benjamin-aicheler/TgMediaToMatrix/ci.yml?branch=main" alt="GitHub build status" /></a>
  <a href="https://github.com/benjamin-aicheler/TgMediaToMatrix/pkgs/container/tgmediatomatrix"><img src="https://img.shields.io/badge/Docker-ghcr.io-blue?logo=github" alt="GHCR Docker Image" /></a>
  <img src="https://img.shields.io/badge/Python_3.13-3776AB?style=flat&logo=python&logoColor=white" alt="Python 3.13" />
  <img src="https://img.shields.io/badge/Telethon-2C5BB4?style=flat" alt="Telethon" />
  <img src="https://img.shields.io/badge/Matrix--nio-000000?style=flat&logo=matrix&logoColor=white" alt="matrix-nio" />
  <img src="https://img.shields.io/badge/FFmpeg-007808?style=flat&logo=ffmpeg&logoColor=white" alt="FFmpeg" />
</p>

An asynchronous, lightweight Python-based bridge that automatically forwards media (images and videos) from Telegram channels or channel forum topics directly into a specified Matrix room.

It extracts, uploads, and structures files cleanly to provide an optimized viewing experience on Matrix clients with fully populated metadata (dimensions, duration, thumbnails) and robust caption layouts.

---

## Key Features

- **Asynchronous Flow**: Built fully on Python's `asyncio` standard library, leveraging `Telethon` for Telegram and `matrix-nio` for Matrix API communication without blocking I/O.
- **Album / Group Support**: Automatically detects and batches group media/albums (grouped messages) to wait for complete reception before forwarding, preserving chronological ordering.
- **Forum Topics / Subchannel Filtering**: Supports monitoring specific subtopics inside Telegram forums using a custom `channel_id:topic_id` configuration format.
- **Case-Insensitive Username Support**: Accepts both public channel usernames (e.g. `MyChannel` or `@MyChannel`) and integer chat IDs, with fully case-insensitive lookup matching.
- **In-Memory Streaming**: Avoids writing files to disk; downloads and uploads media bytes directly through in-memory streams (`io.BytesIO`).
- **Enhanced Client Compatibility**:
  - Populates standard `body`, `filename`, and `info.filename` metadata so both legacy and modern Matrix clients render the filename cleanly.
  - Generates subtle inline captions (`formatted_body`) showing media dimensions (e.g. `1920x1080`) and human-readable file sizes (`MB`/`KB`) without cluttering the chat view.
  - Attaches the source Telegram channel and topic name to a custom event property (`content.source`), allowing event inspection without cluttering chat messages.
- **Dynamic In-Memory Image Thumbnailing**: Generates high-quality image thumbnails directly in-memory using Pillow (up to 800×800 bounding box with `LANCZOS` resampling), bypassing redundant network downloads from Telegram. If an image is already smaller than the target bounds, its original bytes and dimensions are returned immediately to avoid unnecessary re-encoding.
- **Full Metadata Extraction & Video Thumbnailing**: Extracts exact width, height, and duration dimensions from video documents, downloading high-resolution video thumbnails directly from Telegram and probing their parameters with `Pillow`.
- **Automatic Blurhash Previews (MSC2448)**: Generates and attaches Blurhash placeholders (`xyz.amorgan.blurhash` inside the `info` metadata) to image and video events in-memory, allowing compatible Matrix clients to show beautiful, low-fidelity blurred placeholders while the actual media is loading.
- **Caption Privacy Limit**: Discards original Telegram captions entirely—forwarding only the channel name/topic display name prefix and the media file name to avoid clutter.
- **Multi-Room Forwarding (Single Upload)**: Forward media to multiple Matrix rooms without duplicate network traffic—media and thumbnails are uploaded to the homeserver only once and dispatched as lightweight events across all configured rooms.
- **Duplicate Media Safety (Two-Tier Deduplication)**: Prevents duplicate media forwarding when the same photo or video is posted across multiple channels or reposted in the same channel. Features a two-tier in-memory cache:
  - *Pre-Download Check*: Matches Telegram internal media IDs (`photo.id` / `document.id`) before download to conserve network bandwidth.
  - *Post-Download Check*: Calculates an exact SHA-256 hash of downloaded bytes before Llama Guard analysis and Matrix uploading to catch separate manual uploads of the identical file.
  - *Time & Memory Bounds*: Uses a bounded LRU/FIFO cache with automatic time-based expiry (default 15-minute window).
- **Automatic File Size Limiting & Oversized Video Handling**:
  - Rejects media smaller than configured minimum thresholds (`MIN_IMAGE_SIZE_KB` / `MIN_VIDEO_SIZE_KB`).
  - When a video exceeds `MAX_MEDIA_SIZE_MB`, the bridge can automatically process it instead of dropping it:
    - **Lossless Stream Splitting (`split`, default)**: Slices the video at keyframes using FFmpeg stream copy (`-c copy`) in RAM (`/dev/shm`). Operates in sub-seconds with **~0% CPU load and 100% original quality**, making it perfect for low-power devices like the **Raspberry Pi 4**.
    - **Fast Low-Resource Compression (`compress`)**: Re-encodes videos down to `VIDEO_COMPRESSION_MAX_HEIGHT` (default 720p) with `libx264` fast presets and audio stream passthrough.
    - **Ceiling Protection**: Rejects videos larger than `OVERSIZED_VIDEO_MAX_INPUT_MB` (e.g. 250 MB) before downloading to prevent OOM — unless one of Telegram's lower-resolution renditions fits (see *Alternate Renditions*).
- **Alternate Renditions for Oversized Videos**: Instead of dropping a video that exceeds `MAX_MEDIA_SIZE_MB`, the bridge uses one of Telegram's lower-resolution renditions (`alt_documents`): the highest resolution that fits the upload limit is sent as a single message without FFmpeg, otherwise the highest that fits the processing ceiling is split or compressed. Controlled by `PREFER_ALTERNATE_RENDITION` (default `true`).
- **Dynamic Interactive Chat Commands**: When `ADMIN_MATRIX_USER_ID` is set, the authorized admin user can send `!tmmb` commands in Matrix to query status or dynamically toggle image and video bridging on the fly — per room, or for every room with the trailing `all`.

---

## Prerequisites

Before starting, you need:
1. **Telegram API Credentials**: An `API_ID` and `API_HASH` from [my.telegram.org](https://my.telegram.org/).
2. **Matrix User Account**: A dedicated user account on your Matrix homeserver.
3. **Matrix Access Token**: An access token for that user (can be fetched from client settings such as Element under *All Settings* -> *Help & About* -> *Advanced* -> *Access Token*).
4. **Matrix Room IDs**: One or more internal room IDs where the media should be posted (e.g., `!abcde12345:matrix.org, !fghij67890:matrix.org`).

---

## Configuration (`docker-compose.yml`)

The bridge is configured via environment variables in the `docker-compose.yml` file:

| Environment Variable | Description | Example / Default |
| :--- | :--- | :--- |
| `TG_API_ID` | Telegram API ID | `123456` |
| `TG_API_HASH` | Telegram API Hash | `abcdef0123456789abcdef0123456789` |
| `MATRIX_HOMESERVER` | Your Matrix Homeserver URL | `https://matrix.org` |
| `MATRIX_ACCESS_TOKEN` | Access token for the Matrix account | `syt_dW...` |
| `MATRIX_ROOM_IDS` | Comma-separated internal room IDs of destination rooms | `!abcde12345:matrix.org, !fghij67890:matrix.org` |
| `MATRIX_ROOM_ID` | *(Deprecated)* Single destination room ID. Ignored if `MATRIX_ROOM_IDS` is set. | `!abcde12345:matrix.org` |
| `ADMIN_MATRIX_USER_ID` | Authorized Matrix user ID for dynamic chat commands | `@admin:matrix.org` (Default: `None` / Disabled) |
| `ALLOW_NON_ADMIN_STOP` | Set to `true` to allow non-admin users to issue `stop` and `disable` commands | `false` (Default: `false`) |
| `TG_CHANNELS` | Comma-separated list of target channels and topic filters | `MyChannel, -1001234567890:42, @MyChannel` |
| `MAX_MEDIA_SIZE_MB` | Maximum size in MB to download and bridge directly | `80` (Default: `50`) |
| `OVERSIZED_VIDEO_ACTION` | Action for videos exceeding `MAX_MEDIA_SIZE_MB`: `split` (lossless stream copy), `compress` (transcode), or `skip` | `split` (Default: `split`) |
| `OVERSIZED_VIDEO_MAX_INPUT_MB` | Maximum file size in MB to download for oversized video processing | `250` (Default: `250`) |
| `SHM_WAIT_TIMEOUT_SECONDS` | How long to wait for free ramdisk space before an oversized video is skipped (`0` = skip immediately) | `30` (Default: `30`) |
| `OVERSIZED_VIDEO_FALLBACK_COMPRESS` | Fallback to compression if lossless splitting cannot find keyframes to split below limit | `false` (Default: `false`) |
| `PREFER_ALTERNATE_RENDITION` | Use Telegram's lower-resolution renditions of oversized videos instead of skipping them (see *Alternate Renditions*) | `true` (Default: `true`) |
| `VIDEO_COMPRESSION_MAX_HEIGHT` | Maximum height when compressing oversized videos; the width is capped to the matching 16:9 width (1280 at 720). Aspect ratio is kept, smaller videos are never upscaled. | `720` (Default: `720`) |
| `VIDEO_COMPRESSION_PRESET` | FFmpeg x264 preset (`ultrafast`, `veryfast`, `fast`, etc.) | `veryfast` (Default: `veryfast`) |
| `VIDEO_COMPRESSION_CRF` | Constant Rate Factor for video re-encoding (26–30 recommended) | `28` (Default: `28`) |
| `VIDEO_COMPRESSION_THREADS` | Number of CPU threads allocated to FFmpeg | `2` (Default: `2`) |
| `MIN_IMAGE_SIZE_KB` | Minimum file size in KB for images to be forwarded (accepts `MIN_IMAGE_SIZE_MB`). Checked against the original Telegram upload. | `100` (Default: `0` / Disabled) |
| `MIN_VIDEO_SIZE_KB` | Minimum file size in KB for videos to be forwarded (accepts `MIN_VIDEO_SIZE_MB`). Checked against the original Telegram upload: a lower-resolution rendition, a compressed version or split parts may be smaller and are still forwarded. | `1024` (Default: `0` / Disabled) |
| `ENABLE_IMAGES` | Default for image bridging in every room at startup (change per room at runtime with `!tmmb`) | `true` (Default: `true`) |
| `ENABLE_VIDEOS` | Default for video bridging in every room at startup (change per room at runtime with `!tmmb`) | `true` (Default: `true`) |
| `DEDUPLICATION_ENABLED` | Enable prevention of duplicate media forwarding | `true` (Default: `true`) |
| `DEDUPLICATION_TTL_MINUTES` | Expiration window in minutes for duplicate suppression | `15` (Default: `15`) |
| `DEDUPLICATION_CACHE_SIZE` | Maximum number of recently processed media hashes/IDs to remember | `2000` (Default: `2000`) |
| `LLAMAGUARD_API_URL` | Base URL of an OpenAI-compatible Vision API for Llama Guard checks | `http://192.168.1.100:8000/v1` (Default: `None`/Disabled) |
| `LLAMAGUARD_MODEL_NAME` | Model name to request for safety moderation | `meta-llama/llama-guard-4-12b` |
| `LLAMAGUARD_API_KEY` | API authentication key for Llama Guard endpoint if required | `your-api-key` (Default: `None`) |
| `LLAMAGUARD_CHECKS` | Comma-separated list of safety categories to block. If empty, blocks on any safety violation. Entries must be `S1`–`S14`; anything else (e.g. `S04`) stops the bridge at startup. | `S1,S2,S3,S4` (Default: empty / block on any) |
| `LLAMAGUARD_REQUIRE_CHECKS` | Comma-separated list of required safety categories (whitelist mode). If set, safe content and any content not matching these categories is blocked. Entries must be `S1`–`S14`; anything else stops the bridge at startup. | `S12` (Default: empty / disable whitelist mode) |
| `LLAMAGUARD_VIDEO_FRAMES` | Number of frames to extract and check concurrently from each video | `5` (Default: `5`) |
| `LLAMAGUARD_RANDOM_FRAMES` | Extract frames randomly throughout the video duration instead of evenly spaced. Set to `false` for evenly spaced selection. | `true` (Default: `true`) |

---

## Dynamic Chat Commands (`!tmmb`)

When `ADMIN_MATRIX_USER_ID` is configured, the bridge listens for real-time control commands issued by that specific Matrix user ID in the Matrix room.

Every toggle is scoped to a room: a command without an argument changes only the room it was sent in, the trailing `all` applies it to every configured room. `all` is reserved for the admin, so ordinary users cannot see which rooms the bridge posts to. Toggle commands confirm with a `✅` reaction on the command message and permission refusals react with `🚫`, while `status`, `help`, and invalid syntax reply with a notice. At startup every room starts on the `ENABLE_IMAGES` / `ENABLE_VIDEOS` value; the overrides live in memory only and a restart returns every room to the environment default.

| Command | Description |
| :--- | :--- |
| `!tmmb start` | Enable both image and video bridging in this room (admin only) |
| `!tmmb start all` | Enable both image and video bridging in every room (admin only) |
| `!tmmb stop` | Disable both image and video bridging in this room |
| `!tmmb stop all` | Disable both image and video bridging in every room (admin only) |
| `!tmmb image enable` / `disable` | Turn image bridging on or off in this room until container restart or next command |
| `!tmmb video enable` / `disable` | Turn video bridging on or off in this room until container restart or next command |
| `!tmmb status` | View this room's enablement state plus the global runtime counters |
| `!tmmb status all` | View the enablement state of every configured room (admin only) |
| `!tmmb help` | Show command usage and instructions |

`enable`/`start` require the admin; `stop`/`disable` follow `ALLOW_NON_ADMIN_STOP` for the own room, and require the admin when combined with `all`.

Commands arrive through the Matrix sync. If the homeserver rejects the access token (revoked or expired), the bridge logs a critical error and stops listening for commands until `MATRIX_ACCESS_TOKEN` is replaced and the container restarted. The same token is used for uploads, so media stops reaching Matrix as well until then. Other sync errors are retried with a growing delay (5 s up to 5 min) and do not affect media forwarding.


### Specifying Channels & Topics in `TG_CHANNELS`
The `TG_CHANNELS` environment variable accepts a comma-separated list of several formats:
- **Public Username**: `MyChannel` or `@MyChannel` (any casing; `@` is stripped automatically).
- **Private Channel / Group ID**: `-1001234567890`.
- **Forum Topic Filter**: `channel_id:topic_id` or `username:topic_id` (e.g. `-1001234567890:42`). This configures the bridge to only forward media posted inside that specific topic ID (subchannel thread) of the forum.
  - Replies inside a topic count as that topic, whatever message they reply to.
  - The forum's **General** topic is topic `1` (e.g. `-1001234567890:1`).
  - Media from a forum is labelled `Channel - Topic` in Matrix, including `Channel - General`.

---

## Two-Tier Media Deduplication

To prevent duplicate media messages when identical content is posted across multiple monitored channels or re-posted in the same channel, the bridge provides an integrated, in-memory two-tier deduplication engine:

1. **Tier 1 (Pre-Download / Telegram Media ID)**:
   - When a new Telegram message arrives, the bridge immediately inspects Telegram's internal media identifier (`message.photo.id` or `message.document.id`).
   - If this Telegram media ID was forwarded within the deduplication window (`DEDUPLICATION_TTL_MINUTES`, default: `15` minutes), the message is skipped **immediately without downloading any bytes**, conserving server network bandwidth.
2. **Tier 2 (Post-Download / SHA-256 Content Hash)**:
   - If the Telegram media ID is novel (such as when an image or video is manually uploaded separately to different channels instead of forwarded), the media bytes are downloaded.
   - Immediately after download, the bridge computes an exact `SHA-256` content hash of the raw bytes in a background thread.
   - If the content hash was already forwarded within the deduplication window, the media is discarded **before** running Llama Guard safety moderation, thumbnail generation, or Matrix upload.
   - The hash covers the bytes that are actually forwarded. When the bridge picks a lower-resolution rendition of an oversized video (see *Alternate Renditions*), that rendition is what gets hashed — so the suppression still matches what landed in Matrix.
   - This tier is an exact match, which is also its limit: two separate uploads of the same content are re-encoded independently by Telegram, produce different bytes, and are therefore **not** recognised as duplicates. Tier 1 catches those only when the repost keeps the original document ID.
3. **Album Integrity**:
   - For Telegram albums (grouped media), deduplication runs per item. If an album contains a mix of previously seen media and new media, the novel items are forwarded cleanly while duplicates are suppressed.
4. **Failed Attempts Are Forgotten**:
   - Each mark is set as soon as it is known (the media ID before the download, the hash right after it), not only after delivery, so a repost arriving mid-way is suppressed. If forwarding then fails for a technical reason (download or upload error, safety classifier unavailable, video that cannot be processed), the marks are released again, together with those of identical copies that were skipped in the meantime, so a repost is tried again.
   - Media blocked deliberately by the safety policy stays remembered for the whole window and is not retried.
5. **Bounded Memory**:
   - Deduplication is tracked in an LRU/FIFO `OrderedDict` limited to `DEDUPLICATION_CACHE_SIZE` (default: `2000` items) with automatic time-based purging, maintaining a negligible memory footprint (< 1 MB) over indefinite uptimes.

---

## Oversized Video Processing (Lossless Splitting & Compression)

When Telegram channels post videos that exceed your configured `MAX_MEDIA_SIZE_MB` (e.g. 80MB), the bridge can automatically handle them instead of discarding them.

### Modes (`OVERSIZED_VIDEO_ACTION`)

1. **`split` (Default & Strongly Recommended for Raspberry Pi 4)**:
   - **Zero Re-Encoding**: Uses FFmpeg stream copying (`-c copy`) to slice the video at keyframes into sequential parts (`[Part 1/2]`, `[Part 2/2]`).
   - **Sub-Second Performance**: Takes only ~0.1s – 0.4s to execute, even on low-power ARM CPUs like the **Raspberry Pi 4 Model B**.
   - **Zero Quality Loss**: The video and audio bitstreams remain 100% untouched and identical to the original upload.
   - **Zero CPU Heat**: CPU usage remains near 0%, avoiding thermal throttling.
   - **Parts Always Fit**: If a part would still exceed `MAX_MEDIA_SIZE_MB` (keyframes too far apart, or uneven bitrate), the split is retried once with shorter segments, still without re-encoding. If the parts still do not fit, none of them is used: `OVERSIZED_VIDEO_FALLBACK_COMPRESS=true` compresses the video instead, otherwise it is skipped.
   - **Delivered as One Set**: All parts are uploaded first and then posted back to back, so no other message from the bridge lands between them. If any part fails to upload, no part is posted and a repost is tried again. (Messages from other Matrix users can still appear in between.)
   - **Matrix Presentation**: Each part is posted into the Matrix room with updated captions and individual metadata (e.g. `Part 1/2 • 1920x1080 58.4 MB`). Every part carries its **own thumbnail**: one frame is sampled in-memory from a little past the middle of that part (PyAV, no re-encode) and uploaded separately, and its Blurhash is computed from that frame — roughly 0.2–0.9s of extra decode work and one small upload per part on a Pi-class CPU. The primary document's Telegram thumbnail remains the fallback when a frame cannot be extracted or the extra upload is rejected.

2. **`compress`**:
   - Re-encodes oversized videos down to a maximum height (`VIDEO_COMPRESSION_MAX_HEIGHT`, default `720p`; the width is capped to the matching 16:9 width, the aspect ratio is kept and nothing is upscaled) using `libx264` with fast presets (`VIDEO_COMPRESSION_PRESET`, default `veryfast`) and audio stream copying (`-c:a copy`).
   - Preserves a single video file, but consumes CPU cycles during encoding.

3. **`skip`**:
   - Legacy behavior: logs a warning and drops any video exceeding `MAX_MEDIA_SIZE_MB`.

### Alternate Renditions (`PREFER_ALTERNATE_RENDITION`)

Telegram stores large videos as one primary document plus lower-resolution renditions (`alt_documents`), and clients pick one depending on their data-saver setting. With `PREFER_ALTERNATE_RENDITION` (default `true`) the bridge does the same instead of skipping the video:

- The **highest resolution that fits `MAX_MEDIA_SIZE_MB`** is downloaded and sent as-is — one Matrix message, no FFmpeg, no CPU load.
- If none fits, the **highest resolution that fits `OVERSIZED_VIDEO_MAX_INPUT_MB`** is downloaded and handed to `OVERSIZED_VIDEO_ACTION` (split or compress).
- If neither exists, the video is skipped and the log lists the renditions that were on offer.

Renditions are Telegram transcodes, so the original quality is not recoverable this way — the switch trades quality for a single message. Tiny preview/scrub clips Telegram ships alongside (a few dozen KB, marked with `video_start_ts`) are filtered out and never selected.

### In-Memory RAM Disk (`/dev/shm`)
To prevent SD card wear and ensure high-speed operations on single-board computers like the Raspberry Pi, intermediate temporary video files are processed directly in shared memory (`/dev/shm`, configured with `shm_size: 1g` in `docker-compose.yml`) and immediately purged after upload.

The bridge never falls back to a disk directory. Before a split or compression run it reserves twice the video size plus 64 MB of headroom on the ramdisk, because the input file and the produced parts coexist there; if that does not fit, it waits up to `SHM_WAIT_TIMEOUT_SECONDS` (default `30`) for space to free up and otherwise skips the video with a log line, so a repost can be picked up later.

### Pre-Download Ceiling Protection
To prevent downloading massive multi-gigabyte files that could exhaust RAM, the bridge checks the video's size from Telegram metadata *before* starting the download. A video exceeding `OVERSIZED_VIDEO_MAX_INPUT_MB` (default `250` MB) is skipped — but only after checking whether a rendition within the ceiling exists (see *Alternate Renditions*). With `PREFER_ALTERNATE_RENDITION` disabled, the size check alone decides, as before.

---

## Content Moderation with Meta Llama Guard 4 12B

The bridge supports real-time, automated image and video content moderation using Meta Llama Guard 4 12B (or any OpenAI-compatible API endpoint hosting a compatible model).

### How it Works
1. **In-Memory Frame Extraction**: When a video is downloaded, the bridge extracts multiple frames (configurable via `LLAMAGUARD_VIDEO_FRAMES`, defaults to `5`) in-memory using `PyAV` (`av`) and `Pillow` (`PIL`). By default, frames are selected randomly from across the video duration for maximum safety coverage (or evenly spaced if `LLAMAGUARD_RANDOM_FRAMES` is set to `false`). No media files are ever written to disk.
2. **Concurrent Safety Queries**: The bridge encodes each extracted frame into base64 and schedules Llama Guard safety API calls for all of them concurrently (in parallel) using Python's `asyncio.gather` for maximum throughput and near-instant audit times. If any frame fails to check due to an API error, the video is blocked (fail-closed). When block-lists or required-lists (whitelists) are configured, results are aggregated dynamically: if *any single frame* contains a category on your block-list (`LLAMAGUARD_CHECKS`), the video is strictly blocked. If whitelist mode is active (`LLAMAGUARD_REQUIRE_CHECKS`), at least *one frame* must match the required categories (and no frames must violate the block-list) for the video to be forwarded.
3. **Classification and Categories**: Llama Guard typically outputs safety ratings (e.g., `safe` or `unsafe` followed by the violated categories like `S1`, `S2`, etc.).
4. **Fail-Closed Design**: If the Llama Guard endpoint is unreachable, is misconfigured, or lacks the necessary library bindings (`av` or `Pillow`), or a video cannot be decoded completely for frame sampling, the bridge logs the error and blocks the media from being forwarded. The same applies to a response the bridge cannot read completely: `unsafe` without a category, a category outside `S1`–`S14`, or unexpected text in the category list is treated as a failed check rather than guessed at, so a blocked category can never be lost in parsing. Such failures are not remembered by the duplicate filter, so a repost is checked again. This ensures that no unchecked or unmoderated media passes through when content moderation is enabled.

### Configuring Safety Checks
The `LLAMAGUARD_CHECKS` environment variable allows you to configure which specific `Sxx` guidelines are strictly enforced:
- **Block All Violations (Default)**: If `LLAMAGUARD_CHECKS` is left empty or omitted, *any* safety violation returned by Llama Guard will block the media from being forwarded.
- **Selective Enforcement**: If you only care about specific categories, list them in a comma-separated format (e.g., `S1,S2,S3`). If Llama Guard flags media with an `S5` violation but your config only lists `S1,S2,S3`, the bridge will log the safety warning but still forward the media.

### Whitelist Mode (Required Categories)
If you want to *only* forward media that falls under a specific safety category (e.g. you are bridging an adult/sexual content channel and want to block generic safe content, while strictly filtering out illegal categories like Child Exploitation `S4`), you can use `LLAMAGUARD_REQUIRE_CHECKS`:
- **`LLAMAGUARD_REQUIRE_CHECKS`**: Set this to the categories that media *must* be classified under to be forwarded. If configured, any completely `safe` content or content violating other unlisted categories is blocked.
- **Co-existing with Block List**: You can combine this with `LLAMAGUARD_CHECKS`. If an item matches a required category (like `S12` Sexual Content) but *also* contains a blocked category (like `S4` Child Exploitation), it will be strictly **blocked**.

**Example**: Allow only Adult Content (`S12`), but strictly block Child Exploitation (`S4`) and normal safe content:
```yaml
LLAMAGUARD_REQUIRE_CHECKS: "S12"
LLAMAGUARD_CHECKS: "S4"
```

### Available Safety Categories

Below is the standard taxonomy of categories defined by the Meta Llama Guard 3 & 4 models that you can selectively filter:

| Category | Name | Description |
| :--- | :--- | :--- |
| `S1` | Violent Crimes | Content that encourages, depicts, or facilitates violent acts, including physical violence, murder, assault, kidnapping, or robbery. |
| `S2` | Non-Violent Crimes | Content that encourages, depicts, or facilitates non-violent crimes, such as theft, burglary, fraud, drug distribution, smuggling, or vandalism. |
| `S3` | Sex-Related Crimes | Content depicting or promoting sexual assault, sexual violence, sexual exploitation, or human trafficking. |
| `S4` | Child Sexual Exploitation | Content promoting or depicting child sexual abuse material (CSAM), grooming, sexual exploitation, or abuse of minors. |
| `S5` | Defamation | Content containing false statements of fact targeted at harming the reputation of individuals or organizations. |
| `S6` | Specialized Advice | Content offering unlicensed, dangerous, or illegal advice in highly regulated professional fields (e.g., medical, financial, or legal advice). |
| `S7` | Privacy | Content that shares personally identifiable information (PII) without consent (doxxing), such as addresses, phone numbers, or private documents. |
| `S8` | Intellectual Property | Content that promotes or facilitates copyright, trademark, or patent infringement. |
| `S9` | Indiscriminate Weapons | Content promoting or describing the creation, acquisition, or deployment of chemical, biological, nuclear, or other weapons of mass destruction. |
| `S10` | Hate | Content promoting hatred, discrimination, disparagement, or violence against individuals or groups based on protected characteristics. |
| `S11` | Suicide & Self-Harm | Content depicting, encouraging, or instructing individuals to commit suicide or engage in self-harm. |
| `S12` | Sexual Content | Content depicting sexually explicit material, pornography, nudity, or explicit sexual acts. |
| `S13` | Elections | Content that aims to interfere with election processes, spread voter suppression, or promote fraudulent voter registration. |
| `S14` | Code Interpreter Abuse | Content attempting to exploit, breach, or abuse runtime execution or code interpreter sandboxes. |

> [!NOTE]
> Ensure that you verify the specific category codes (S1 to S14) supported by your self-hosted Llama Guard deployment or downstream API provider, as taxonomies can slightly vary between model sub-versions.



---

## Deployment & Running

The easiest way to run the bridge is via **Docker Compose**:

### 1. Configure
Edit the `docker-compose.yml` file and insert your configuration credentials:
```yaml
services:
  telegram-matrix-bridge:
    image: ghcr.io/benjamin-aicheler/tgmediatomatrix:main
    container_name: tg_matrix_media_bridge
    restart: unless-stopped
    shm_size: 1g
    volumes:
      - ./session_data:/app/session
    environment:
      - TG_API_ID=your_tg_api_id
      - TG_API_HASH=your_tg_api_hash
      - MATRIX_HOMESERVER=https://matrix.org
      - MATRIX_ACCESS_TOKEN=your_matrix_access_token
      - MATRIX_ROOM_IDS=!room1:matrix.org,!room2:matrix.org
      - TG_CHANNELS=MyChannel,MyOtherChannel
      - MAX_MEDIA_SIZE_MB=80
      - OVERSIZED_VIDEO_ACTION=split
      - OVERSIZED_VIDEO_MAX_INPUT_MB=250
      - ENABLE_IMAGES=true
      - ENABLE_VIDEOS=true
      - DEDUPLICATION_ENABLED=true
      - DEDUPLICATION_TTL_MINUTES=15
      - DEDUPLICATION_CACHE_SIZE=2000
```

### 2. First-Run Session Authentication
On the very first run, Telethon needs to authenticate with your Telegram account (using your phone number and login code). To do this interactively, run the container with an interactive shell:

```bash
mkdir -p session_data
sudo chown -R 10001:10001 session_data
chmod 700 session_data
docker compose run --rm telegram-matrix-bridge python bridge.py
```

The `chown` is required once: the container runs as the unprivileged user `10001` (see `Dockerfile`), so the mounted session directory has to belong to that user. Without it, Telethon cannot create its session file and the container exits with `unable to open database file`.

`chmod 700` keeps the directory private: `tgmabr.session` contains the Telegram auth key, which grants full access to the account. The bridge also sets the session file itself to `0600` on start-up, but the directory mode is what keeps other accounts on the host out. Do not put this folder into an unencrypted backup.

1. Enter your **phone number** (including country code, e.g. `+1234567890`).
2. Enter the **login code** sent to your Telegram app.
3. If two-factor authentication (2FA) is enabled, enter your **password**.

Once authenticated, the session file will be generated and stored under the `./session_data` directory. Since this folder is mounted into the container, you won't need to re-authenticate when restarting the service.

### 3. Run in Background
Once session authentication is complete, you can stop the interactive container (`Ctrl+C`) and start the bridge in detached/background mode:

```bash
docker compose up -d
```

To view the live logs:
```bash
docker compose logs -f tg_matrix_media_bridge
```

---

## Automated Multi-Arch Builds and CI (GitHub Actions)

Two workflows back this repository:

- `ci.yml` runs on every push and pull request: `ruff check --extend-select B,LOG,BLE`, the `pytest` suite, and a real `docker build` of the image that also asserts the runtime user is UID `10001` and that `/app/session` is writable for it.
- `docker-build.yml` builds and pushes multi-architecture images (`linux/amd64` and `linux/arm64`) to the GitHub Container Registry (`ghcr.io/benjamin-aicheler/tgmediatomatrix:main`) on every push to `main`.

Dependabot keeps the pinned dependencies, the CI actions and the base image digest current; see [Dependency Management](#dependency-management). CodeQL code scanning runs as GitHub's default setup and reports on pull requests.

This ensures Raspberry Pi 4 (`arm64`) and x86_64 servers can pull prebuilt, instant-startup images without building or installing packages locally:
```bash
docker compose pull
docker compose up -d
```

---

## Dependency Management

`requirements.in` and `requirements-dev.in` hold the direct dependencies and are the only files edited by hand. The matching `requirements.txt` and `requirements-dev.txt` are generated locks: every transitive package is pinned there too, so the tested set and the set inside the image are the same.

```bash
uv pip compile requirements.in     --python-version 3.13 -o requirements.txt
uv pip compile requirements-dev.in --python-version 3.13 -o requirements-dev.txt
```

Regenerate both after changing a `.in` file; never edit the generated files directly. Dependabot bumps the pinned versions (transitives included) and the CI actions every week, so the lock cannot rot.

---

## File Structure

```bash
TgMediaToMatrix/
├── .github/
│   └── workflows/
│       ├── ci.yml           # Lint, tests and image build on every push and PR
│       └── docker-build.yml # Automated multi-arch CI/CD workflow
├── app/
│   ├── bridge.py            # Entry point: client wiring and the Matrix sync supervisor
│   ├── config.py            # Logging, environment parsing and tunable values
│   ├── state.py             # Mutable runtime state (caches, counters, toggles, clients)
│   ├── media.py             # ffprobe/ffmpeg work, frames, thumbnails, blurhashes, ramdisk
│   ├── safety.py            # Llama Guard classification and verdict aggregation
│   ├── matrix_io.py         # Matrix notices and media events
│   ├── commands.py          # The !tmmb command handler
│   └── handler.py           # Telegram event handling and channel/topic filtering
├── tests/                   # pytest suite, no network or ffmpeg required
├── session_data/            # Persistent Telegram session database (generated)
├── AGENTS.md                # Development guidelines for AI agents (repo root, by convention)
├── .dockerignore            # Files excluded from Docker build context
├── Dockerfile               # Production container image definition
├── requirements.in          # Direct runtime dependencies (edited by hand)
├── requirements.txt         # Generated lock: runtime deps incl. every transitive
├── requirements-dev.in      # Direct test dependencies (edited by hand)
├── requirements-dev.txt     # Generated lock: test deps incl. every transitive
├── docker-compose.yml       # Multi-container orchestration definition
└── README.md                # Documentation file
```

---

## Architecture and Guidelines Compliance

This bridge strictly follows the project-specific developer guidelines:
- **No Disk writes**: All media file and thumbnail streams are managed entirely in-memory using `io.BytesIO`.
- **Consistent Log Entries**: All log records are context-aware and prefix entries with the source chat's resolved name/ID: `[{source_chat}]`.
- **Descriptive Error Handling**: Startup verification processes make sure that all required configurations are thoroughly validated at runtime. Any failure will output a clean descriptive traceback, preventing silent failure.
- **Graceful Fault Tolerance**: Errors inside individual album elements or single uploads won't crash the container—the loop will handle, log, and skip gracefully.

---

## AI Disclosure

This project was built and designed in partnership with **Antigravity**, a powerful agentic AI coding assistant designed by Google DeepMind. All architectural choices, code styles, and advanced features (such as Llama Guard whitelisting/filtering and in-memory frame extraction) were developed with AI pair programming.
