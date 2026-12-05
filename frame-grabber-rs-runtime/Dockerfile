FROM debian:bookworm-slim

RUN apt-get update \
    && DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends ffmpeg ca-certificates tini tzdata \
    && rm -rf /var/lib/apt/lists/* \
    && useradd --system --uid 10001 --create-home --home-dir /frame_grabber app \
    && mkdir -p /frame_grabber/logs /frame_grabber/temp \
    && chown -R app:app /frame_grabber

LABEL org.opencontainers.image.title="FrameGrabber-rs runtime base" \
      org.opencontainers.image.description="Debian bookworm-slim runtime with ffmpeg, tini, timezone and app user"
