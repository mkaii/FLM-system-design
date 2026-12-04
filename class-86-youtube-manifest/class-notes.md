# Class 86 — YouTube: Upload → Transcode → Stream

## 1. Upload (pre-signed URL + multipart)

| Step | Who | What happens |
|---|---|---|
| Problem | — | `POST /videos` with 1–256 GB in the body → API server stuck for an hour |
| 1 | Client → App server | `POST /videos` with **metadata only** (title, size) |
| 2 | App server → S3 | `CreateMultipartUpload` → gets `uploadId`; signs **1 URL per part** (no S3 call per URL) |
| 3 | App server → DB | Video row: `status: UPLOADING`, parts list all `NotUploaded` |
| 4 | Client → S3 | PUTs each part directly to its URL; S3 returns an **ETag** per part |
| 5 | Client → App server | Sends ETags → DB marks parts `Uploaded` |
| 6 | Network drops | Resume **per part**: done parts stay in S3; re-send only missing ones (ask for fresh URLs if expired) |
| 7 | Client → S3 | `CompleteMultipartUpload` → S3 joins parts into `raw/42.mp4` |

| Fact | Value |
|---|---|
| How many URLs? | File size ÷ part size (1 GB ÷ 10 MB = 100) |
| Single URL (no multipart) | Only small files; max 5 GB |
| Part limits | 5 MB – 5 GB each, max 10,000 parts |

## 2. Processing: who does what

| Component | Lives on | Reads from | Writes to | Job |
|---|---|---|---|---|
| S3 | AWS storage | — | `video-uploaded-q` (via event) | "New file arrived" |
| RabbitMQ server | Its own machines | — | — | Holds the queues |
| Orchestrator | Its own servers | `video-uploaded-q`, `transcode-done-q` | `transcode-jobs-q` | **Manager**: split video, create jobs, count completions, write manifest, mark READY |
| Transcode workers | 100s of machines running ffmpeg | `transcode-jobs-q` | `transcode-done-q`, S3 | **Labour**: download 1 segment → decode → re-encode (e.g. 720p) → upload → ack |

```
① S3 ──"file uploaded"──▶ [video-uploaded-q]
② Orchestrator reads it → splits raw into segments (S3) → writes jobs ──▶ [transcode-jobs-q]
③ Workers pull jobs → transcode → upload to S3 → "done" ──▶ [transcode-done-q]
④ Orchestrator counts done → all done → writes manifests to S3 → DB: READY
```

| Number of jobs (example) | |
|---|---|
| 10-min video ÷ 4-sec segments | 150 segments |
| × resolutions (360p, 720p, 1080p, 4K) | × 4 |
| = transcode jobs | **600** |

| Upload chunks vs segments | Upload chunks | Segments |
|---|---|---|
| Split by | Bytes (5–10 MB) | Time (2–10 sec), at a keyframe |
| Who splits | Client | Orchestrator (ffmpeg) |
| Purpose | Safe, resumable transfer | Parallel transcoding + streaming |

## 3. Why RabbitMQ (not Kafka) for transcode jobs

| Situation (600 jobs, 100 workers) | Kafka (10 partitions) | RabbitMQ (1 queue) |
|---|---|---|
| Workers busy at once | Max 10 (1 per partition per group); 90 idle | All 100 (competing consumers) |
| Job 7 slow (3 min) | Jobs 8, 9, 10 in that partition **wait** (offset moves in order) | Only that worker busy; others take 8, 9, 10 |
| Worker crashes on job 7 | Commit → job lost; don't commit → partition stuck | No ack → job redelivered; 3 fails → dead-letter queue |
| After job done | Kept for days, never needed again | Deleted on ack |
| Tracking "done" | One offset number per partition | Each message acked separately, any order |

| | RabbitMQ | Kafka |
|---|---|---|
| Worker gets | A copy | A copy |
| Original while processing | Stays, marked **unacked** (hidden from others) | Stays, visible to all groups |
| When done | Ack → **deleted** | Commit offset → **kept** |
| One-liner | Hands out a job, deletes on ack | Keeps the message, moves a bookmark |

> Frame it: "slow, independent unit of work, done once by any free worker, may fail and retry" → **work queue (RabbitMQ)**. "Fact many services read, new readers need history" → **Kafka** (e.g. a `video-ready` event for notifications/search).
> Separate queues per resolution only if workers differ (4K → GPU machines).

## 4. Manifests and .ts files (HLS)

| File | Stored | Contains | Player loads it |
|---|---|---|---|
| Master manifest `master.m3u8` | S3 / CDN | List of qualities → URL of each **sub-manifest** | Once, at start |
| Sub-manifest `720p/index.m3u8` (one per quality) | S3 / CDN | List of that quality's **.ts segment URLs**, in order, with duration | When player picks that quality |
| Segment `720p/seg_001.ts` | S3 / CDN | ~10 sec of actual video + audio (the transcoded output) | One by one while watching |
| DB row | Metadata DB | `{videoId, status: READY, manifestUrl}` | Via API, before playback |

```
master.m3u8 ──▶ 360p/index.m3u8  ──▶ seg_001.ts, seg_002.ts …
            ──▶ 720p/index.m3u8  ──▶ seg_001.ts, seg_002.ts …
            ──▶ 1080p/index.m3u8 ──▶ seg_001.ts, seg_002.ts …
```

| Line in a sub-manifest | Meaning |
|---|---|
| `#EXT-X-PLAYLIST-TYPE:VOD` | Finished video (not live) |
| `#EXT-X-TARGETDURATION:11` | No segment longer than 11 s |
| `#EXTINF:10.000,` + next line URL | "Next segment is 10 s long, here is its URL" |

## 5. Live demo (Chrome DevTools)

| # | Do | Students see |
|---|---|---|
| 1 | Open `https://test-streams.mux.dev/x36xhzz/x36xhzz.m3u8` (or `https://hlsjs.video-dev.org/demo/`), Cmd+Option+I → **Network**, click **All**, Cmd+R | All requests |
| 2 | Filter `m3u8` | Master (`x36xhzz.m3u8`) + sub-manifests (`..._ld_7.m3u8` = low, `..._fhd_7.m3u8` = 1080p) |
| 3 | Click a sub-manifest → **Response** | List of `#EXTINF:10.000` + `.ts` URLs |
| 4 | Filter `.ts`, play | Segments download one by one (first `ld`, then `fhd` = adaptive bitrate) |
| 5 | Drag progress bar to a new time | Only segments near that time are fetched |
| 6 | Throttling → **Slow 4G** | New segments switch to `ld` |
| 7 | YouTube: Network filter `videoplayback` | Same idea; segments from `googlevideo.com` (YouTube CDN); quality list in `ytInitialPlayerResponse.streamingData` |
