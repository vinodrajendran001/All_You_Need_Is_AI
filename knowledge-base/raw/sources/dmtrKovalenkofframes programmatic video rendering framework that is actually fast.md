---
title: "dmtrKovalenko/fframes: programmatic video rendering framework that is actually fast"
source: "https://github.com/dmtrKovalenko/fframes?utm_source=tldrnewsletter"
author:
published:
created: 2026-12-24
description: "programmatic video rendering framework that is actually fast - dmtrKovalenko/fframes"
tags:
  - "clippings"
---
![fframes](https://github.com/dmtrKovalenko/fframes/raw/main/landing/brand/fframes-wordmark.svg)

   [![fframes on Trendshift](https://camo.githubusercontent.com/dd0ee18896575676988c697c8ec04df73ca4d383a0d5b3fff8642c641633a45c/68747470733a2f2f7472656e6473686966742e696f2f6170692f62616467652f7265706f7369746f726965732f323636313630)](https://trendshift.io/repositories/266160?utm_source=repository-badge&utm_medium=badge&utm_campaign=badge-repository-266160)

**Video vibe coding framework that is actually fast.**

fframes-intro-1080p.mp4<video src="https://private-user-images.githubusercontent.com/16926049/681139266-9fdfd7b6-121b-4b49-bbf4-6f34d240f3a5.mp4?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3OTgxMTUwNDMsIm5iZiI6MTc5ODExNDc0MywicGF0aCI6Ii8xNjkyNjA0OS82ODExMzkyNjYtOWZkZmQ3YjYtMTIxYi00YjQ5LWJiZjQtNmYzNGQyNDBmM2E1Lm1wND9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNjEyMjQlMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjYxMjI0VDEyMTkwM1omWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPWNiMGM4NGVlMjViZmI1MjkwYzY3OTExNTM2NmI5NDRkYWUxYjgxMjQ3ZTkxOTA0NTY5MTAwZDJkOTQyZGM1MGImWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0JnJlc3BvbnNlLWNvbnRlbnQtdHlwZT12aWRlbyUyRm1wNCJ9.7zQ3IqXVD7MTb2dSVLnBPiBefx7Qa5gHr8atBew4fJs" controls="controls"></video>

---

## What is it for

fframes is a framework for rendering videos from code. Assuming you are not going to write the thousands lines of code for a video yourself our goal is **quick and efficient** iteration speed for your AI agent, **great and useful real time preview for you**, and **fastest in industry rendering speed** (we are over 30x faster than remotion).

## Get started

Start with a skill and ask your favorite AI agent to make something you want. Then iterate.

```
npx skills add https://fframes.studio
```

## Here is how your videos composed in the code

Every frame is an SVG tree returned by a Rust function, written with the `svgr!` macro. From [examples/hello-world](https://github.com/dmtrKovalenko/fframes/blob/main/examples/hello-world/src/hello_world.rs), shortened: a square moves along a timeline and a line of text prints the current frame.

**Show the code**
```
impl Video for HelloWorldVideo<'_> {
    const FPS: usize = 30;
    const WIDTH: usize = 1920;
    const HEIGHT: usize = 1080;

    fn duration(&self) -> fframes::Duration<'_> {
        fframes::Duration::Seconds(30.)
    }

    fn audio(&self) -> AudioMap<'_> {
        AudioMap::none()
    }

    fn render_frame(&self, frame: Frame, ctx: &FFramesContext) -> fframes::Svgr<'_> {
        fframes::svgr!(
            <svg
                xmlns="http://www.w3.org/2000/svg"
                viewBox="0 0 1920 1080"
                width={ctx.current_video_size.width}
                height={ctx.current_video_size.height}
            >
                <rect
                    x="400"
                    y="400"
                    width="200"
                    height="200"
                    fill="blue"
                    transform={frame.animate(fframes::timeline!(
                        at 0., animate Transform::translate(0, 0) => Transform::translate(200, 480), Easing::Linear,
                        at 2. => 6.0, animate Transform::translate(200, 480) => Transform::translate(750, -400), Easing::Linear,
                        at 6.0 => 10.0, animate Transform::translate(750, -400) => Transform::translate(1310, 480), Easing::Linear,
                    ))}
                />

                <text
                    x="100"
                    y="440"
                    font-family="JetBrains Mono"
                    font-size="74"
                    font-weight="500"
                    fill="#3b5563"
                >
                    {format!("This frame index: {}, second: {:.2}", frame.index, frame.seconds())}
                </text>
            </svg>
        )
    }
}
```

## Native preview

Play your project with `cargo run --release -- preview`. Click the video to pause, then use `,` and `.` to step one frame at a time. [See the native player and its controls](https://github.com/dmtrKovalenko/fframes/blob/main/fframes-native-player).

[![Native player paused on the GPU scene, above a filmstrip and three audio lanes](https://github.com/dmtrKovalenko/fframes/raw/main/fframes-native-player/screenshots/fframes-intro.webp)](https://github.com/dmtrKovalenko/fframes/blob/main/fframes-native-player)

## Examples

Select a poster to watch the video or a project name to browse the source.

From the repository root, use `just preview podcast` for the native player or `just render podcast` to export. For projects with an `editor/editor-bridge` directory, `just run podcast` opens the web editor. Replace `podcast` with a project name below.

### Motion and launch videos

#### fframes-intro

The 128-second [launch video](https://x.com/0xfflock/status/2104432561200279774) syncs the animation to the beat of the soundtrack.

[![Watch fframes-intro](https://github.com/dmtrKovalenko/fframes/raw/main/examples/_previews/fframes-intro.jpg)](https://github.com/user-attachments/assets/9fdfd7b6-121b-4b49-bbf4-6f34d240f3a5)

#### signal-lab

A 24-second motion study with animated product UI, charts and a technical explainer.

[![Watch signal-lab](https://github.com/dmtrKovalenko/fframes/raw/main/examples/_previews/signal-lab.jpg)](https://github.com/user-attachments/assets/d03e5fe7-4782-4a67-9571-e435ed367477)

#### made-of-motion

A 20-second adaptation of a reference film with pixel art, a perspective carousel, thermal shaders and vector ink.

[![Watch made-of-motion](https://github.com/dmtrKovalenko/fframes/raw/main/examples/_previews/made-of-motion.jpg)](https://github.com/user-attachments/assets/3c51ccae-3541-4c79-817c-f544cf83e415)

#### beta

Our beta announcement video combines multiple scenes.

[![Watch beta](https://github.com/dmtrKovalenko/fframes/raw/main/examples/_previews/beta.jpg)](https://github.com/user-attachments/assets/fee736cc-e6e4-4ad6-b2a8-ca2ad287ab53)

#### marketing

Our 2021 announcement video with audio visualization.

[![Watch marketing](https://github.com/dmtrKovalenko/fframes/raw/main/examples/_previews/marketing.jpg)](https://github.com/user-attachments/assets/963e7f80-e13a-44a2-95de-63684e175006)

### Shaders and 3D

#### shaders

SVG clips a Shadertoy raymarcher into a card over an SkSL background.

[![Watch shaders](https://github.com/dmtrKovalenko/fframes/raw/main/examples/_previews/shaders.jpg)](https://github.com/user-attachments/assets/2a97f8d0-abb9-4b24-9149-cde560b1efcb)

#### shader-mode

A 31-second shader promo with reference audio, a moving panel wall, native preview footage and 18 GPU shader programs, rendered with Skia on Metal or Vulkan.

The preview is silent because the repository omits the soundtrack.

[![Watch shader-mode](https://github.com/dmtrKovalenko/fframes/raw/main/examples/_previews/shader-mode.jpg)](https://github.com/user-attachments/assets/53bed61f-6478-471b-81c1-125a3054ee18)

#### neon-triangle

A minimal shader clip built to make banding and motion artifacts easy to spot.

[![Watch neon-triangle](https://github.com/dmtrKovalenko/fframes/raw/main/examples/_previews/neon-triangle.jpg)](https://github.com/user-attachments/assets/8f15791f-0dc4-4589-bec4-c63e4ec0f912)

#### arm

In this 37-second GPU-rendered 3D short, a robot spells fframes, drops a letter and picks it up again.

[![Watch arm](https://github.com/dmtrKovalenko/fframes/raw/main/examples/_previews/arm.jpg)](https://github.com/user-attachments/assets/f752ebc6-6d7c-4304-abb6-27becc64801c)

#### svg-in-3d

A rotating 3D monitor displays an SVG interface with a 3D cube and an SVG logo. All four layers stay on the GPU.

[![Watch svg-in-3d](https://github.com/dmtrKovalenko/fframes/raw/main/examples/_previews/svg-in-3d.jpg)](https://github.com/user-attachments/assets/09432a37-4bd9-42ac-b068-ce92f59695af)

### Audio and video

#### captions

Caption presets and custom word highlights using the `Captions` module.

[![Caption presets and custom word highlights](https://github.com/dmtrKovalenko/fframes/raw/main/examples/_previews/captions.png)](https://github.com/dmtrKovalenko/fframes/blob/main/examples/_previews/captions.png)

#### audio-announce

Animated sound waves and automatic subtitles.

[![Watch audio-announce](https://github.com/dmtrKovalenko/fframes/raw/main/examples/_previews/audio-announce.jpg)](https://github.com/user-attachments/assets/2b6706b8-562d-41fe-97aa-cc8198980001)

#### podcast

An audio visualization for a podcast placeholder video.

[![Watch podcast](https://github.com/dmtrKovalenko/fframes/raw/main/examples/_previews/podcast.jpg)](https://github.com/user-attachments/assets/602f32c6-4c4c-4d07-b5e9-da5e9dfe80ad)

#### teej-podcast

A two-speaker podcast with video and chapter markers.

[![Watch teej-podcast](https://github.com/dmtrKovalenko/fframes/raw/main/examples/_previews/teej-podcast.jpg)](https://github.com/user-attachments/assets/fb57ae04-f908-4787-9ef0-bd440d36b1a4)

#### anamorphic-video

Decode a clip with non-square pixels at its intended display size. [View the rendered frame](https://github.com/dmtrKovalenko/fframes/blob/main/e2e/snapshots/anamorphic-video/50p.png).

### Animation and rendering

#### hello-world

A minimal video to start with if you want to read the code.

[![Watch hello-world](https://github.com/dmtrKovalenko/fframes/raw/main/examples/_previews/hello-world.jpg)](https://github.com/user-attachments/assets/4731c533-c120-44d0-8022-e09600d0c52f)

#### tiktok

A vertical video with audio visualization.

[![Watch tiktok](https://github.com/dmtrKovalenko/fframes/raw/main/examples/_previews/tiktok.jpg)](https://github.com/user-attachments/assets/20dda3c9-8c44-4ea9-9663-860527d635be)

#### lottie

An 18-second vertical video with Lottie animations and music synthesized in Rust.

[![Watch lottie](https://github.com/dmtrKovalenko/fframes/raw/main/examples/_previews/lottie.jpg)](https://github.com/user-attachments/assets/3736d334-624b-42b5-870d-0afd39cfe3ff)

#### conference-splash-screen

One splash screen per conference talk, rendered in batch.

[![Watch conference-splash-screen](https://github.com/dmtrKovalenko/fframes/raw/main/examples/_previews/conference-splash-screen.jpg)](https://github.com/user-attachments/assets/066d349e-aad6-4d03-b76b-25ad8ccdf8eb)

#### low-poly-art

Animal illustrations with thousands of polygons stress-test the renderer.

[![Watch low-poly-art](https://github.com/dmtrKovalenko/fframes/raw/main/examples/_previews/low-poly-art.jpg)](https://github.com/user-attachments/assets/71f0b506-e37b-4e56-8064-b9bbc57cdfad)

#### ripple

Two butterfly koi circle a pond. A falling petal reveals the Bézier handles that shape the fish, and a second petal brings the color back.

[![Red and gold koi swimming among water lilies](https://github.com/dmtrKovalenko/fframes/raw/main/e2e/snapshots/ripple/0.png)](https://github.com/dmtrKovalenko/fframes/blob/main/examples/ripple)

#### pixel-memory

My dog's memorial video generator (totally randomized).

[![Watch pixel-memory](https://github.com/dmtrKovalenko/fframes/raw/main/examples/_previews/pixel-memory.jpg)](https://github.com/user-attachments/assets/fdddfc5e-72f2-4e5f-8ebe-892b9025ee1f)

## Without an agent

```
cargo install --locked cargo-fframes
cargo fframes new my-video
cd my-video && cargo run --release -- preview
```

From this repository, preview any example with `just preview <example>`:

```
just preview hello-world
just preview teej-podcast --software-decode
```

The preview timeline sits below landscape and square videos and to the left of portrait videos. The bottom timeline grows into extra vertical space. Hover over its top edge to reveal the resize handle. Drag to resize the filmstrip and waveforms, or double-click the edge to restore automatic sizing. Drag the filmstrip to scrub, or click a scene marker to pause on its first frame. Use `[` and `]` to jump between scenes and `,` and `.` to step one frame. Press `Space` to play or pause. Fullscreen keeps the timeline visible. In a window, press `Shift+T` to hide the timeline and `T` to bring it back.

Right-click the picture to pause and comment, or hold the right button and drag to draw freehand. Release to type at the starting point. Drag with either button to add more strokes. Hold Shift while dragging for a rectangle. Click outside the input before typing to discard the draft and its marks. Use `Cmd/Ctrl+Z` to undo text edits and marks in order, and `Cmd/Ctrl+Shift+Z` to redo. On macOS, use Option with the arrow keys to move by word or paragraph and Command to move to the ends of lines or the draft. Hold Shift to select as you move. `Option+Delete` and `Ctrl+W` delete the preceding word. `Cmd+Delete` deletes to the start of the displayed line and `Ctrl+U` deletes to the previous line break. Use `Shift+Enter` or `Option+Enter` for a new line. Press `Enter` or click the arrow to send. The picture stays paused. Press `Esc` to discard a draft.

The JSON field `anchor` holds the original right-click position as `[x, y]` in video pixels. Drawing and undoing marks leave the anchor in place.

During playback and scrubbing, comments and their marks fade in and out within five seconds on either side of the annotated frame. The window ends at scene boundaries. A comment made during a crossfade appears only while both scenes overlap. Click a comment card or an orange timeline marker to open the full note and jump to its frame. The left and right arrow keys browse sent comments, including multiple comments on the same frame. Press `Space` to resume playback.

In a terminal, each send shows the note and frame first, followed by the video, scene, timecode, pin and any annotated PNG. Set `NO_COLOR=1` for plain text. Pipe stdout or use `preview --json` to receive one flushed JSON line per submission, even while the window is open. The event starts with `"event":"fframes.review"`, `text` and `frame`. If present, `image_path` comes next so the agent can open the drawing right away.

After the first submission, click **Copy all** above the timeline or use `Cmd/Ctrl+Shift+C` to copy every submitted comment for an agent. The clipboard always contains the JSON lines in submission order, including marks and comments from other scenes. Unsent drafts stay out of the export. Comments live in memory until the window closes. An agent running a [live review](https://github.com/dmtrKovalenko/fframes/blob/main/skills/fframes-video/SKILL.md#follow-live-preview-comments) should keep reading stdout until the preview exits and process the last lines on exit. Submitting a comment does not start a new agent turn. Each event includes the video title, zero-based frame, FPS, seconds, timecode, overlapping scenes and their local frames, text and annotations. Anchors, rectangles and freehand stroke `bounds` use video pixels from the top left, independent of the window size. Bounds give the sampled stroke's `x`, `y`, `width` and `height`. Inspect the PNG for the shape and direction of a drawing.

Submitting a drawing or selection saves a full-resolution PNG of the frame with that comment’s marks. Both stdout and **Copy all** include the absolute `image_path`, e.g. `/tmp/fframes-review/1797216000123456789.png` on Unix. Other platforms use the system temporary directory. The image stays local after the preview closes. An agent on a different machine needs a copy of the file. Text-only comments omit `image_path`. Freehand points stay in memory for playback. The rendered video is unchanged.

On macOS the studio tries VideoToolbox for supported source videos and falls back to software for unsupported formats. `preview --software-decode` uses the CPU for decoding while keeping the selected drawing backend. Playback and filmstrip workers release idle source decoders. The GPU preview draws each scene through Skia directly into the window drawable or swapchain. The default buffer holds up to four prepared scene trees, and only the frame under the pointer is prepared while you drag the timeline. Decoders reuse the pixel buffers of frames that no scene tree holds any more. The native player can also draw through Skia on the CPU, directly into the window buffer. This is separate from the tiny-skia project backend selected by `cargo fframes new --backend cpu`.

`cargo fframes new` takes `--template single-scene|multi-scene`, `--format landscape|portrait|square|uhd`, `--fps`, `--title` and `--backend`. On macOS and Linux (arm64, x86\_64) the first build downloads prebuilt Skia and ffmpeg libraries and takes under a minute on a fast machine; other targets and feature combinations compile them from source (up to ~20 minutes). Later builds take seconds. To track `main`, install with `--git https://github.com/dmtrKovalenko/fframes`.

A project generated with `--backend cpu` skips Skia and does not include the `preview` command. To inspect a frame without the preview window, run:

```
cargo fframes new my-cpu-video --backend cpu --yes
cd my-cpu-video && cargo run --release -- frame 1s
```

## Requirements

[Rust](https://www.rust-lang.org/learn/get-started) and, for working on the editor, [NodeJS](https://nodejs.org/en/download/). fframes links ffmpeg's libav libraries statically. A prebuilt build is downloaded for macOS and Linux (arm64 and x86\_64) and compiled from source for other targets or `FFMPEG_FORCE_BUILD=1`; either way the system encoders they link against have to be installed.

The examples enable `fframes/build-portable` on native non-Windows targets. CI builds the whole workspace, combining the examples' x264, x265, VPX and Opus features; no published FFmpeg archive currently matches that combination, so it falls back to a source build. Without `build-portable`, that build uses `-march=native -mtune=native`. Caching it and restoring it on a runner with a different CPU can cause `SIGILL` (illegal instruction). The feature omits those flags for source builds while keeping matching prebuilt downloads enabled, and also applies to FFmpeg used by the compile-time media macro.

Within this workspace, use the same setting for native builds that will be cached or run on other machines:

```
[target.'cfg(not(any(target_arch = "wasm32", windows)))'.dependencies]
fframes = { workspace = true, features = ["build-portable"] }
```

`build-portable` also enables FFmpeg's source-build support, so the examples exclude Windows (which links a shared FFmpeg installation) and browser targets. Setting `FFMPEG_MARCH` or `FFMPEG_MTUNE`, even to an empty string, bypasses prebuilt downloads; prefer the feature when you want portable source fallbacks and prebuilt downloads.

**macOS**
```
brew install pkg-config ffmpeg x264 x265 opus nasm ninja
```
**Linux**

for debian based distros:

```
sudo apt-get install -y yasm nasm ffmpeg libx264-dev libx265-dev libopus-dev libclang-dev clang ninja-build libvpx-dev libasound2-dev
```

for arch based distros:

```
sudo pacman -S ninja yasm nasm ffmpeg x264 x265 opus clang
```

for nix users:

```
nix-shell
```
**Windows**

On Windows ffmpeg is not compiled from source. Instead fframes links a prebuilt **FFmpeg 9.0** shared build (for example [`ffmpeg-n9.0.2-39-g7adfbe40dc-win64-gpl-shared-9.0.zip`](https://github.com/BtbN/FFmpeg-Builds/releases/download/autobuild-2026-10-31-12-59/ffmpeg-n9.0.2-39-g7adfbe40dc-win64-gpl-shared-9.0.zip) from the month-end [BtbN/FFmpeg-Builds `autobuild-2026-10-31-12-59` release](https://github.com/BtbN/FFmpeg-Builds/releases/tag/autobuild-2026-10-31-12-59), the same archive Windows CI uses; the `latest` release no longer has FFmpeg 9.0 builds) and needs LLVM for bindgen:

```
winget install LLVM.LLVM
# unzip the ffmpeg build somewhere, then point the build to it:
$env:FFMPEG_DIR = "C:\ffmpeg-n9.0.2-39-g7adfbe40dc-win64-gpl-shared-9.0"
$env:LIBCLANG_PATH = "C:\Program Files\LLVM\bin"
# the ffmpeg DLLs must be reachable when building (proc macros load them) and running
$env:PATH = "$env:FFMPEG_DIR\bin;$env:PATH"
```

`vcpkg install ffmpeg` works as well instead of `FFMPEG_DIR`. Codecs come from the prebuilt build, so leave the codec features (`h264`, `h265`,...) off: they request a from-source ffmpeg build which is not supported on Windows.

**Codecs**

Cargo features of the `fframes` crate choose which codecs and hardware acceleration libraries are linked:

```
[dependencies]
# this will enable and try to link libx264 during the build
fframes = { version = "1", features = ["h264", "libav-agree-gpl"] }
```

All the build and linking of codecs and other system libs are leveraging the ffmpeg build system, so for troubleshooting please refer the [ffmpeg compilation guide](https://trac.ffmpeg.org/wiki/CompilationGuide).

**Troubleshooting**
- **Build fails in `ffmpeg-sys-fframes`:** a system library from the list above is missing (`nasm`, `pkg-config`, the codec packages).
- **Build fails in the Skia bindings with a bindgen or libclang error** (only when Skia is compiled from source, e.g. with both `metal` and `vulkan` enabled): point `LIBCLANG_PATH` at a working libclang, on macOS Xcode's: `export LIBCLANG_PATH=$(xcode-select -p)/Toolchains/XcodeDefault.xctoolchain/usr/lib`.
- **Text renders in the wrong font:** `inspect` reports `No match for ... font-family`; put the font file in the project's `media/` folder and use its exact family name.

## Working on fframes

Agents working on fframes itself should start from [AGENTS.md](https://github.com/dmtrKovalenko/fframes/blob/main/AGENTS.md). For humans, install the [just](https://github.com/casey/just) command runner and init the repo:

```
npm install --global pnpm # the package manager for the nodejs based editor
cargo install --locked just cargo-watch wasm-bindgen-cli wasm-pack
just init-repo
just watch-editor # in a separate terminal, to work on the editor
```