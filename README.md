# Video Subtitle Burner Skill

Reusable AI-agent skill for creating scene-synchronized Chinese video narration and burned-in subtitles.

## Defaults

- Microsoft **Yunyang Neural** Chinese male voice
- Original audio fully replaced when requested
- Scene-aware narration and subtitle timing
- Digital silence between narration segments
- No aggressive denoise on clean neural speech
- Mandatory checks for clipping, silence floor, duration, and scene alignment

## Microsoft Scout

Download:

- [`dist/video-subtitle-burner-skill.zip`](dist/video-subtitle-burner-skill.zip)
- [`SKILL.md`](SKILL.md)

Import or copy the skill into your Scout skills directory, then invoke:

```text
/video-subtitle-burner
```

## GitHub Copilot

The repository includes:

```text
.github/skills/video-subtitle-burner/SKILL.md
```

Fork or copy that directory into a repository to make the skill available to GitHub Copilot agents that support repository skills.

## Requirements

- Windows or another environment with FFmpeg
- Python
- `imageio-ffmpeg`
- `edge-tts`
- Optional local Whisper/whisper.cpp model for transcription

Install the Python dependencies:

```powershell
python -m pip install imageio-ffmpeg edge-tts
```

## Privacy

- Video and audio stay local.
- Local Whisper transcription is preferred.
- Only narration text is sent to Microsoft neural TTS when Yunyang voice synthesis is used.
- No source videos, credentials, or user data are included in this repository.

## License

MIT
