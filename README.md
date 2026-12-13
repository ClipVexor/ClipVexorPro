# ClipVexor PRO

![ClipVexor PRO logo](./clipvexor-logo.png)

**Create more. Edit less. Pay once.**

AI-powered video clipping and editing for content creators.

![Windows 11](https://img.shields.io/badge/Windows-11-0078D4) ![Version 34](https://img.shields.io/badge/Version-34-8B5CF6) ![Release candidate](https://img.shields.io/badge/Status-Release%20candidate-orange) ![Local AI](https://img.shields.io/badge/AI-Local-8B5CF6)

[Features](#features) · [Getting started](#getting-started) · [Pricing](#pricing--availability) · [Support](#support)

---

## Meet ClipVexor PRO

ClipVexor PRO brings AI-assisted short-form clipping, full-length YouTube editing and manual timeline editing into one Windows application. Import your footage, let the AI suggest edits, customise the result and export content for your audience.

Designed for YouTubers, streamers, podcasters, video editors and short-form creators who want more control over their workflow without mandatory monthly AI subscriptions.

## Inside ClipVexor

### Creator workspace

![Main dashboard](screenshots/dashboard.png)

## Features

### 📱 TikTok & Shorts Studio

- AI-assisted highlight discovery from long videos.
- TikTok-optimised 1080 × 1920 portrait exports at 30 FPS by default.
- Four editing styles: Smart Auto, Viral Podcast, Gaming & Entertainment, and Clean & Professional.
- Adjustable editing intensity, clip length and AI Director instructions.
- Automatic speech transcription, animated captions and keyword emphasis.
- Face-aware reframing, reaction zooms, emojis and sound effects where supported.
- Local AI suggestions for descriptions, five relevant hashtags, hooks, cover titles and pinned comments.
- Batch importing of local files and supported video URLs.

![Automatic clipping and AI Director](screenshots/short-form.png)

### 🎬 Timeline Studio

- Drag, trim, split, reorder and delete video segments.
- Editable text, captions, stickers, effects and audio layers.
- Custom image, GIF, picture-in-picture video and music imports.
- Adjustable video framing, position, size and two-point motion animations.
- Video thumbnails, source and imported audio waveforms, and transcript-based cuts.
- Undo, redo, local draft recovery, resizable panels and full-screen editing.
- Versioned timeline exports so you can keep previous variations.

![Multitrack editing workspace](screenshots/timeline.png)

### 🖥️ YouTube Studio

- Import full-length raw recordings and detect quiet gaps.
- Review and adjust the suggested cuts before rendering.
- Add your own intro, outro and background music.
- Adjust music volume, speech ducking and optional fades.
- Apply basic audio and colour enhancement.
- Generate AI-assisted YouTube titles, descriptions and tags from source excerpts.
- Export full-length 1920 × 1080 H.264 MP4 videos while retaining the original footage.

![Long-form editing workspace](screenshots/youtube.png)

### 📈 Growth Centre

- Organise a publishing queue and content research.
- Track followers, views, likes and other performance metrics.
- Prepare captions, hooks and hashtags for upcoming posts.
- Optional authorised TikTok statistics access; publishing is manual.

![Growth Command Centre](screenshots/growth.png)

### AI Content & Thumbnail Studio (V33–34)

- Generate three cover designs from actual video frames.
- Face-aware portrait selection, background separation, cinematic styling and editable headlines.
- Prepare captions, hashtags, Shorts titles, opening hooks and pinned comments using local AI.
- Review and customise results before publishing.

V32 also expands automatic reaction effects and caption styling. Background removal and local AI copy quality vary by source.

### 🤖 Local AI

ClipVexor uses Whisper for speech recognition and optionally Ollama for local language and visual analysis. Local AI generation does not require a paid AI API or a monthly ClipVexor subscription. Results vary with the source material, model and hardware. All AI-generated edits and publishing copy should be reviewed before publication.

## Getting started

1. Contact the creator for the current official installer and availability.
2. Install ClipVexor PRO and complete dependency and model setup.
3. Activate with your device-bound licence key.
4. Choose TikTok & Shorts Studio, YouTube Studio or Timeline Studio.
5. Import media that you own or have permission to use.
6. Generate or edit your video, review the result and export.

## System requirements

| Component | Recommended configuration |
| --- | --- |
| Operating system | Windows 11, 64-bit (target platform) |
| Processor | Modern multi-core CPU |
| Memory | 16 GB RAM or more recommended |
| Graphics | Compatible NVIDIA GPU for supported NVENC short-form exports; CPU processing is available |
| Storage | At least 15 GB free for setup, plus space for models, projects and exports |
| Internet | Required for dependency/model setup, URL imports and online services |

These are indicative recommendations, not a certified minimum hardware specification. Processing time varies with footage length and model size. Long-form YouTube rendering currently uses CPU encoding. Some models may require additional memory and disk space.

## Pricing & availability

### FREE vs PRO

| Feature | FREE preview | PRO early access |
| --- | --- | --- |
| Price | Free | **£29.99 one-time introductory price** |
| Short-form export | 720 × 1280, watermarked | 1080 × 1920, optional watermark |
| Source duration | 15 minutes | No edition-imposed limit |
| Suggestions per analysis | Up to 3 | No edition-imposed limit |
| Basic subtitles and trimming | Included | Included |
| Advanced AI Director | — | Included |
| Timeline and YouTube Studios | — | Included |
| Growth Centre and Content Studio | — | Included |

No mandatory monthly ClipVexor subscription or paid AI API for local processing.

**Availability:** PRO V34 is an early-access build; FREE V31.2 is a preview. Ask the creator for the current installer and activation instructions. Clean Windows setup, dependency distribution review and full commercial validation remain outstanding. Screenshots show development builds and may display older version labels.

## Current limitations

- AI clipping and caption suggestions are not guaranteed to be accurate or viral.
- Automatic speaker identification, intelligent B-roll, full long-form Timeline Studio integration, and automatic chapters are not yet complete; thumbnail generation uses local frame compositing, not fully generative image AI.
- Some preview effects are approximate; review the exported video for the final result.
- Supported online imports depend on platform rules and availability. No access restrictions or DRM bypass is provided.
- The short-form editor supports layered overlays, not unrestricted independent multi-camera video tracks.
- Live Windows, GPU and clean-install validation remain outstanding for the commercial release.

## Support

For product enquiries, demonstrations or feedback, contact the creator through the official TikTok profile: **[@clip.vexor](https://www.tiktok.com/@clip.vexor)**.

When reporting a problem, include the ClipVexor version, Windows version, hardware specifications, steps to reproduce it and the relevant error message. Do not share licence keys, private footage, passwords or API tokens publicly.

## Technology

Python · Flask · FFmpeg · faster-whisper · Ollama · OpenCV · yt-dlp

## Licensing & responsible use

ClipVexor PRO is proprietary commercial software. Third-party components and AI models remain subject to their respective licence terms. A full distribution licence audit and applicable notices are part of the commercial release process.

Only import, edit and publish media you are authorised to use. ClipVexor does not guarantee views, followers, revenue or monetisation eligibility. No affiliation with TikTok, YouTube or Instagram is implied.

---

**ClipVexor PRO**

*Your footage. Your creativity. Your control.*
