---
name: video-subtitle-burner
description: Generate scene-synchronized Chinese subtitles and clean Microsoft Yunyang neural male narration for local videos, replacing original audio when requested and burning subtitles with FFmpeg.
---

# Video Subtitle Burner

Use this skill for local-video transcription, translation, Chinese narration, subtitle generation, subtitle burning, audio replacement, and audio cleanup. Never overwrite the source video.

## Privacy

- Treat all videos and scripts as private.
- Process locally by default. Never upload user media or transcripts to third-party services.
- Microsoft Edge neural TTS may send only the narration text to Microsoft's speech endpoint; never send source video or audio.
- If the user requires fully offline processing, explain that the neural voice is unavailable offline and ask before falling back.

## Required inputs

Resolve or ask only for missing information:

1. Source video path.
2. Desired narration and subtitle language.
3. Subtitle-only versus burned-in output.
4. Whether original audio should be retained or completely replaced.

## Mandatory Chinese narration standard

When Chinese AI narration is requested:

- Default voice: `zh-CN-YunyangNeural` (Microsoft Yunyang neural male voice).
- Do not use Windows SAPI voices such as Microsoft Kangkang unless the user explicitly requests offline legacy TTS.
- Default prosody: rate `-2%`, pitch `-2Hz`, volume `+0%`.
- Preserve Microsoft, Dynamics 365, SAP, Copilot, Cowork, Joule, MRP, RFQ, and other product terms appropriately.
- Replace original audio completely when the user says no original sound.
- Do not voice-clone a person from a sample unless explicitly authorized; use the approved neural voice instead.

## Tooling

- FFmpeg: first try:

  ```powershell
  python -c "import imageio_ffmpeg; print(imageio_ffmpeg.get_ffmpeg_exe())"
  ```

- Install only if missing:

  ```powershell
  python -m pip install --quiet imageio-ffmpeg
  ```

- Local transcription: prefer `whisper.cpp` with a multilingual model such as `ggml-small.bin`.
- Neural TTS: use `edge-tts`; install only if missing:

  ```powershell
  python -m pip install --quiet edge-tts
  ```

## Workflow

1. Inspect source duration, resolution, frame rate, and audio streams.
2. Extract 16-kHz mono WAV and transcribe locally with Whisper using the correct language or auto-detection.
3. Extract representative frames and detect scene boundaries.
4. Rewrite narration professionally while preserving the original meaning.
5. Align every narration and subtitle segment to the actual visual scene. Never use arbitrary fixed time blocks.
6. Generate one Yunyang neural audio clip per segment using `edge_tts.Communicate`.
7. Convert clips to PCM WAV, preserve all original timeline gaps with digital silence, and fit each clip inside its slot.
8. Prefer shortening text before accelerating speech. Keep local `atempo` at or below `1.35` whenever possible.
9. Apply a short fade-in and fade-out of approximately 30–60 ms to each clip to prevent clicks.
10. Do not apply FFT denoise to clean neural TTS.
11. Concatenate clips and silence to exactly match the source duration.
12. Burn Simplified Chinese subtitles using Microsoft YaHei. Use ASS for consistent styling and wrapping.
13. Render a new MP4. Map only the source video and the new narration audio when replacing original sound.
14. Use AAC 256 kbps when practical.

## Neural TTS example

```python
import edge_tts

communicate = edge_tts.Communicate(
    text="这是中文神经男声演示。",
    voice="zh-CN-YunyangNeural",
    rate="-2%",
    pitch="-2Hz",
    volume="+0%",
)
await communicate.save("segment.mp3")
```

## Subtitle style

Recommended ASS style:

- Font: Microsoft YaHei
- White text
- Dark outline
- Semi-transparent dark background
- Bottom-center alignment
- Keep lines concise and readable

## Speed changes

Apply the same speed factor to video, narration, and subtitles.

For 1.2x playback:

- Video: `setpts=PTS/1.2`
- Audio: `atempo=1.2`
- Subtitles: retime subtitle timestamps, or rely on subtitles already burned into the source video

Never speed up only the audio.

## Clean-audio rules

- Never mix original sound into a replacement narration track.
- Avoid aggressive denoise, which can create metallic artifacts.
- For clean neural TTS, use only:
  - short fades
  - optional gentle limiter such as `alimiter`
  - high-quality AAC encoding
- If legacy or noisy input must be cleaned, use conservative high-pass, low-pass, and declick only after measuring the noise.

## Mandatory validation

Before declaring completion:

1. Confirm output exists and has nonzero size.
2. Confirm final duration matches the intended timeline.
3. Confirm exactly one intended audio stream and no original-audio bleed.
4. Check peak level; no clipping, with maximum below 0 dBFS.
5. Measure at least one known silence interval. Clean inserted silence should be approximately -90 dB or digital silence.
6. Extract frames at the beginning, each major scene boundary, middle, and end.
7. Visually confirm subtitle meaning matches the screen.
8. Check segments around all detected scene changes and any accelerated clips.
9. If alignment is wrong, adjust segment boundaries and rerender. Do not shift the whole track unless the mismatch is globally constant.

## Outputs

Keep the original file. Create human-readable outputs beside it, for example:

- `<name>.zh.srt`
- `<name>.zh-YunyangNeural.mp4`
- A production folder containing:
  - transcript
  - ASS/SRT subtitles
  - segments JSON
  - TTS clips
  - timing report
  - preview frames

Report the final full path and briefly state:

- voice
- subtitle language
- original-audio handling
- duration
- validation status
