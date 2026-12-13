# Whiskey

**Whiskey** is a Windows D3D12 compatibility layer and desktop launcher for Xbox Series titles. Built on VODKA, it brings native 4K rendering, hardware ray tracing and a redesigned Bourbon launcher to NVIDIA RTX PCs.

## What’s new in v0.1.1

- Fixed flickering black squares across sunlit railings, docks and foliage.
- Updated the engine to [VODKA v0.7.0](https://github.com/skuza-oss/vodka/releases/tag/v0.7.0) and improved shader preparation when disk space runs low.
- Added a link in PC Setup to [Spotify Radio v2.0.1](https://github.com/alexguale0508/LARP-SpotifyRadio/releases/tag/v2.0.1). This optional third-party add-on requires separate installation. Compatibility with Whiskey is unverified.

## Graphics and performance

**34.3 FPS at native 4K with ray tracing** — about **56% faster** than the historical stock v0.5.4 result in the same prologue sequence. Upscaling and frame generation were both off.

| Native 4K · Series X | Result |
| --- | ---: |
| Stock v0.5.4 median | 21.95 FPS |
| Whiskey median | **34.3 FPS** |
| Whiskey average across reporting windows | **34.7 FPS** |
| Median frame time | **29.1 ms** |
| Median CPU preparation | **4.8 ms** |

*RTX 4080 16 GB · Core i9-12900K · 3840 × 2160 · 120 seconds · 4,289 frames on the v0.1.0 renderer.*

- Full native 4K lighting coverage with hardware ray tracing enabled.
- Direct GPU resource bindings and optimized shaders for NVIDIA hardware.
- Overlapping graphics and compute work, with direct VRAM uploads available on supported systems.
- All 95 replacement shaders loaded in the reference run, with zero logged dropped draws or pipeline refusals.

## Launcher and updates

The Bourbon launcher brings graphics settings, runtime installation, shader preparation and keyboard and mouse controls together. Whiskey checks for updates on startup and verifies the publisher signature and download checksum before installation. You can choose **Update & Restart** or enable automatic updates.

## Downloads and credits

**[Download Whiskey for Windows x64](https://github.com/nerofrizzy/Whiskey/releases/latest/download/whiskey-win64.zip)** · [Source code](https://github.com/nerofrizzy/Whiskey/releases/latest/download/whiskey-source.zip)

Whiskey uses your own Xbox Series game files.

Created by [@frizzynero on X](https://x.com/frizzynero). Credit goes to [Skuza and Vodka](https://github.com/skuza-oss/vodka) for the foundation.
