---
name: helix-screen-recording
description: >
  Record the screen (and camera/mic) in the browser and produce a shareable
  link — no native app, no install. Use whenever the user works on screen
  recording, "record my screen", loom-style capture, a demo/walkthrough video,
  webcam bubble overlay, shareable recording link, or "הקלטת מסך", "סרטון הדגמה".
  Clean-room replacement for Cap (AGPL); built on native browser APIs, never
  copy Cap code. Pairs with demo-video for scripted product demos.
metadata:
  type: reference
license: MIT (this skill) — native browser MediaRecorder / getDisplayMedia + Supabase (no third-party recorder lib)
---

# HELIX screen-recording — capture, upload, share

## Clean-room note
This is a **clean-room** skill. Screen recording in the browser needs **no
library at all** — it's built on native, standardized web APIs. Do NOT read or
copy from Cap (AGPL-3.0). Everything below is the platform API plus original glue.

## The capability (what Cap does, rebuilt clean)
1. **Capture the screen** — `navigator.mediaDevices.getDisplayMedia({ video, audio })`.
   The browser shows its own picker (tab / window / full screen) — you never see
   other content, the user chooses.
2. **Add camera + mic** — `getUserMedia({ video, audio })` for the webcam bubble
   and voice. Composite screen + camera by drawing both onto a `<canvas>` each
   frame and calling `canvas.captureStream()`, then mix the mic track in.
3. **Record** — `new MediaRecorder(stream, { mimeType: 'video/webm;codecs=vp9' })`;
   collect `dataavailable` chunks into a `Blob`. Prefer WebM/VP9 (or MP4 where the
   browser supports it). Show elapsed time + a stop control.
4. **Upload** — put the final `Blob` in Supabase Storage under a sanitized key;
   for long recordings upload in parts / resumable rather than one giant PUT.
5. **Share** — create a `recordings` row (owner, storage path, duration, size,
   public token). The share page streams the file with HTTP range requests so it
   seeks without downloading the whole thing.
6. **Strip metadata** — for any exported frame/thumbnail image, run it through
   [[strip-image-metadata]] so no EXIF/C2PA rides along.

## Practical rules baked in
- **Stop tracks** — call `track.stop()` on every track when recording ends, or
  the browser keeps the "sharing screen" indicator on and holds the camera.
- **Permissions are per-gesture** — `getDisplayMedia` must be called from a real
  user click; it silently fails otherwise.
- **Memory** — long recordings are large; stream chunks to disk/storage, don't
  hold hours of video in one in-memory Blob.
- **Free-tier length cap** — enforce the max-minutes limit at record time AND
  server-side on upload (don't trust the client clock).
- **Thumbnail** — grab a poster frame via `canvas.drawImage(video, ...)` at ~1s
  for the share card.

## HELIX rules baked in
- **RLS multi-tenant** — `recordings` scoped by owner/tenant; share tokens are
  unguessable and revocable; policies never `USING(true)` for writes.
- **Signed URLs** — private recordings served via short-lived signed URLs, same
  pattern as autofill/resumes; public ones via an explicit token column.
- **Storage keys** — sanitize with the key-sanitizer from [[helix-docx]]
  (Hebrew/space filenames break Supabase Storage otherwise).

## Product mapping
- **demo-video / product demos** — record a walkthrough, get a share link.
- **OPS / SDR** — personalized video messages in outreach.
- **Sign & Forms / CRM** — "here's how to fill this" explainer attached to a deal.

## Guardrails
- Native APIs only — no third-party recorder library, nothing to copy.
- Always `track.stop()` all tracks on end (screen + camera + mic).
- Enforce length/size caps server-side, not just client-side.
- Private by default; sharing is an explicit revocable token.
- Never copy Cap (AGPL) source — this is native-API clean-room.
