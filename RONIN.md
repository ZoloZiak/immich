# Immich ronin fork

Deployment on Zolo Mac (OrbStack), archive on Google Drive.

- Stock official images (server v4), ML container off (profile ml), machineLearning.enabled=false
- External library GooglePhotos-forge -> /external/forge/out (rclone nfsmount, read-only bind)
- No thumbnails: thumbnailGeneration, videoConversion, faceDetection, smartSearch, ocr queues paused; nightly missingThumbnails=false; fullsize disabled. Fork allows job concurrency 0.
- Named volumes immich-db / immich-library (OrbStack fuse bind is unsafe for Postgres)
- Port 127.0.0.1:2283 only, access via tailnet/localhost
- Forge sidecar metadata imported via API: SK+EN description, Forge/OCR/Transcript/Near-dup/Doc blocks, tags incl. forge/category, forge/classification, forge/album
- Fork UI: Forge section in asset detail panel parses those blocks
- Import script: ~/immich_forge_import.py on Mac, resume-safe
