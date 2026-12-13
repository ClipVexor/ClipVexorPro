<div align="center">
  <img src="assets/clipvexor-logo.png" alt="ClipVexor PRO" width="220" />
  <h1>ClipVexor PRO</h1>
  <p><strong>Create more. Edit less. Pay once.</strong></p>
  <p>AI-powered video clipping and editing for content creators.</p>
  <img src="https://img.shields.io/badge/Windows-11-0078D4?style=flat-square&logo=windows" alt="Windows 11" />
  <img src="https://img.shields.io/badge/Version-30.1-8B5CF6?style=flat-square" alt="Version 30.1" />
  <img src="https://img.shields.io/badge/Status-Release%20candidate-orange?style=flat-square" alt="Release candidate" />
  <img src="https://img.shields.io/badge/AI-Local-8B5CF6?style=flat-square" alt="Local AI" />
  <p><a href="#features">Features</a> · <a href="#getting-started">Getting started</a> · <a href="#pricing--availability">Pricing</a> · <a href="#support">Support</a></p>
</div>

---

## Meet ClipVexor PRO

ClipVexor PRO brings AI-assisted short-form clipping, full-length YouTube editing and manual timeline editing into one Windows application. Import your footage, let the AI suggest edits, customise the result and export content for your audience.

Designed for YouTubers, streamers, podcasters, video editors and short-form creators who want more control over their workflow without mandatory monthly AI subscriptions.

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

### 🎬 Timeline Studio

- Drag, trim, split, reorder and delete video segments.
- Editable text, captions, stickers, effects and audio layers.
- Custom image, GIF, picture-in-picture video and music imports.
- Adjustable video framing, position, size and two-point motion animations.
- Video thumbnails, source and imported audio waveforms, and transcript-based cuts.
- Undo, redo, local draft recovery, resizable panels and full-screen editing.
- Versioned timeline exports so you can keep previous variations.

### 🖥️ YouTube Studio

- Import full-length raw recordings and detect quiet gaps.
- Review and adjust the suggested cuts before rendering.
- Add your own intro, outro and background music.
- Adjust music volume, speech ducking and optional fades.
- Apply basic audio and colour enhancement.
- Generate AI-assisted YouTube titles, descriptions and tags from source excerpts.
- Export full-length 1920 × 1080 H.264 MP4 videos while retaining the original footage.

### 📈 Growth Centre

- Organise a publishing queue and content research.
- Track followers, views, likes and other performance metrics.
- Prepare captions, hooks and hashtags for upcoming posts.
- Optional authorised TikTok statistics access; publishing is manual.

### 🤖 Local AI

ClipVexor uses Whisper for speech recognition and optionally Ollama for local language and visual analysis. Local AI generation does not require a paid AI API or a monthly ClipVexor subscription. Results vary with the source material, model and hardware. All AI-generated edits and publishing copy should be reviewed before publication.

## Getting started

1. Obtain the official customer installer when the commercial release is available.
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

<div align="center">
  <h2>£49.99 — proposed one-time price</h2>
  <p>One edition. All included features. No mandatory monthly subscription.</p>
</div>

ClipVexor PRO V30.1 is currently a **release candidate**. The final customer installer, clean-Windows installation, commercial dependency review and end-to-end quality checks must be completed before public sales. This repository does not provide unrestricted source code, private licence tools or a public checkout.

## Current limitations

- AI clipping and caption suggestions are not guaranteed to be accurate or viral.
- Automatic speaker identification, intelligent B-roll, full long-form Timeline Studio integration, automatic chapters and thumbnail generation are not yet complete.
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

<div align="center">
  <strong>ClipVexor PRO</strong><br />
  Your footage. Your creativity. Your control.
</div>
