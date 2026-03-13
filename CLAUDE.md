# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

A Docker-based RTSP media streaming server setup. **MediaMTX** acts as the RTSP server; FFmpeg containers loop video files and push them as RTSP streams, simulating multiple cameras each with a main stream and a sub stream.

## Stream Naming Convention

Every camera follows this pattern:
- `camera<N>/main` — original video, original resolution/codec
- `camera<N>/sub` — MJPEG, 1fps, CIF 352×240, for VMS sub stream / preview

## Setup Commands

```bash
# One-time: convert video to MJPEG sub stream (run on host before docker-compose up)
ffmpeg -i videos/animalVideo.mp4 -vf "scale=352:240" -r 1 -vcodec mjpeg -q:v 3 -an videos/animalVideo_sub_cif.avi

# Start all services
docker-compose -f docker-compose-multiCam.yml up

# Start in background
docker-compose -f docker-compose-multiCam.yml up -d

# Stop
docker-compose -f docker-compose-multiCam.yml down

# View logs
docker-compose -f docker-compose-multiCam.yml logs -f [service-name]
```

## Verifying Streams

```bash
ffplay rtsp://localhost:554/camera1/main
ffplay rtsp://localhost:554/camera1/sub
```

MediaMTX also exposes:
- HTTP API: `http://localhost:8888`
- Web UI: `http://localhost:8181`

## Architecture

```
ffmpeg<N>-main       (loops original .mp4)  ─┐
                                              ├─→ MediaMTX (:8554) → host port 554
ffmpeg<N>-substream  (loops MJPEG .avi)     ─┘
```

All containers share the Docker bridge network `rtsp-net`. FFmpeg containers reference MediaMTX by service name (`mediamtx:8554`).

## Adding a New Camera

1. Add `camera<N>/main: {}` and `camera<N>/sub: {}` to `mediamtx.yml`
2. Add `ffmpeg<N>-main` and `ffmpeg<N>-substream` services in `docker-compose-multiCam.yml`, copying the existing pattern and updating container names, `-i` input paths, and RTSP destination paths
3. Document the `ffmpeg` conversion command for the sub stream in the README

## Key Files

- `docker-compose-multiCam.yml` — service definitions, port mappings, volume mounts
- `mediamtx.yml` — RTSP server config and accepted stream path definitions
- `videos/` — video assets (not in repo; must be provided locally before running)
