# Moving to the Mac with open-source tools

**Status: plan, 2026-12-31.** The user decided to move the project to their Mac and use open-source tools. Nothing below is installed or approved for install yet. Facts come from search summaries unless marked otherwise; check each license on its own page before installing.

## First: which Mac?

Run `system_profiler SPHardwareDataType` and note **only** the chip and memory. Its output includes serial numbers, so never save it here. Also check free disk space with `df -h ~`; models take many gigabytes.

| Memory | Images | Video |
|---|---|---|
| Intel Mac | Not realistic locally | Not realistic locally |
| 8 GB | Unlikely to work well | No |
| 16 to 24 GB | Worth testing with a compressed model | Probably not |
| 32 GB | Should work | Possible with small models, slow |
| 48 GB or more | Should work | Short, low-resolution clips, still slow |

These bands are an estimate from the figures below, not test results.

## Candidate tools

| Job | Candidate | License | Notes |
|---|---|---|---|
| Images, one face | **FLUX.2 [klein] 4B** ([model page](https://huggingface.co/black-forest-labs/FLUX.2-klein-4B)) | Apache 2.0, commercial use allowed | Accepts several reference images. Memory: 8 or 13 GB, sources disagree. **Avoid the 9B version: non-commercial** |
| Running it on a Mac | **[mflux](https://github.com/filipstrand/mflux)** | Believed MIT, confirm | Built for Apple chips and run by command, so Claude can operate it |
| Same, with a visual interface | ComfyUI or Draw Things | Confirm | Only if the user prefers clicking to asking Claude |
| Video | Wan 2.2 | Apache 2.0 | One test: 3 seconds at 832×480 took 9.9 minutes on a 48 GB M5 MacBook Pro |
| Video | LTX-2 family | Own license, free under $10M revenue | One guide says 32 GB minimum on a Mac |
| Editing and captions | FFmpeg and Whisper | Confirm | Light enough for most Macs |
| Voice, English and Spanish | Not researched yet | | Must allow commercial use; no cloning a real voice without written consent |

**Expect:** images are the realistic part. Video is the weak point: at five attempts per finished second, 60 finished seconds means 300 generated seconds, or roughly 16 hours at the speed above, at low resolution. Paid video may still be needed for the samples.

## Order of work

1. Check the chip, memory and free disk space.
2. Propose one image setup with its download size and license. Install only after a go-ahead.
3. Test: run Step A of `look.md` four times. Record the time and quality.
4. If the face is good enough, continue with Steps B and C. If not, fall back to Nano Banana 3 (approved, $5).
5. Only then test one short video clip.

Keep models and drafts outside the repository. It is public.
