# RTSP Server

A Docker-based RTSP streaming server that simulates multiple camera feeds using [MediaMTX](https://github.com/bluenviron/mediamtx) and FFmpeg. Each camera exposes two streams:

- **Main stream** — original video, original resolution and codec
- **Sub stream** — MJPEG, 1 fps, CIF resolution (352×240), intended for VMS thumbnail/preview use

## Requirements

- Docker & Docker Compose
- FFmpeg (installed on the host, for the one-time video conversion below)

## Setup

### Step 1 — Prepare sub stream video files

Sub stream files must be pre-converted before starting the containers. Run the following from the repo root for each camera's video:

```bash
# Camera 1 sub stream (CIF 352x240, 1fps, MJPEG)
ffmpeg -i videos/animalVideo.mp4 \
  -vf "scale=352:240" \
  -r 1 \
  -vcodec mjpeg -q:v 3 \
  -an \
  videos/animalVideo_sub_cif.avi
```

> **Resolution options:**
> - CIF: `scale=352:240` — lighter, suitable for low-bandwidth previews
> - D1:  `scale=720:480` — higher quality sub stream

### Step 2 — Start the server

```bash
docker-compose -f docker-compose-multiCam.yml up
```

Run in background:
```bash
docker-compose -f docker-compose-multiCam.yml up -d
```

Stop:
```bash
docker-compose -f docker-compose-multiCam.yml down
```

## Stream URLs

| Camera | Stream | URL |
|--------|--------|-----|
| Camera 1 | Main | `rtsp://localhost:554/camera1/main` |
| Camera 1 | Sub  | `rtsp://localhost:554/camera1/sub`  |

Test a stream:
```bash
ffplay rtsp://localhost:554/camera1/main
ffplay rtsp://localhost:554/camera1/sub
```

## Ports

| Port | Service |
|------|---------|
| 554  | RTSP streams |
| 8888 | MediaMTX HTTP API |
| 8181 | MediaMTX Web UI |

## How It Works

```
FFmpeg (loop video file) → MediaMTX (RTSP server, port 8554) → clients (port 554)
```

Each camera has two FFmpeg containers: one streaming the original file as the main stream, and one streaming the pre-converted MJPEG file as the sub stream. All containers share the internal Docker network `rtsp-net` and reference MediaMTX by its service name.

## Adding a New Camera

**1. Convert the sub stream video** (run on host):

```bash
ffmpeg -i videos/<your-video>.mp4 \
  -vf "scale=352:240" \
  -r 1 \
  -vcodec mjpeg -q:v 3 \
  -an \
  videos/<your-video>_sub_cif.avi
```

**2. Add paths** in `mediamtx.yml`:

```yaml
camera2/main: {}
camera2/sub: {}
```

**3. Add two services** in `docker-compose-multiCam.yml`:

```yaml
  ffmpeg2-main:
    image: jrottenberg/ffmpeg
    container_name: ffmpeg-camera2-main
    depends_on:
      - mediamtx
    volumes:
      - ./videos:/videos
    command: ["-loglevel", "debug", "-re", "-stream_loop", "-1", "-i", "/videos/<your-video>.mp4", "-c:v", "copy", "-an", "-f", "rtsp", "-rtsp_transport", "tcp", "rtsp://mediamtx:8554/camera2/main"]
    networks:
      - rtsp-net
    restart: on-failure

  ffmpeg2-substream:
    image: jrottenberg/ffmpeg
    container_name: ffmpeg-camera2-sub
    depends_on:
      - mediamtx
    volumes:
      - ./videos:/videos
    command: ["-loglevel", "debug", "-re", "-stream_loop", "-1", "-i", "/videos/<your-video>_sub_cif.avi", "-c:v", "copy", "-an", "-f", "rtsp", "-rtsp_transport", "tcp", "rtsp://mediamtx:8554/camera2/sub"]
    networks:
      - rtsp-net
    restart: on-failure
```

**4. Restart:**

```bash
docker-compose -f docker-compose-multiCam.yml up
```

Camera 2 streams will be available at `rtsp://localhost:554/camera2/main` and `rtsp://localhost:554/camera2/sub`. Repeat for each additional camera, incrementing the number.

## Configuration Files

- `mediamtx.yml` — RTSP server settings and accepted stream path definitions
- `docker-compose-multiCam.yml` — service definitions, port mappings, volume mounts
- `videos/` — video files (not committed to the repo; must be provided locally)
