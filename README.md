# Story Video Tool

Turn a **Skill File** + **Story Line** into an HD video with sound.

- Upload or paste a Skill File (`.md` / `.txt` / `.json`) — style, character, camera, colors, subtitles, ratio, voice
- Add a title and storyline, then generate editable scenes
- Minimum video length: **60 seconds** (presets: 60 / 90 / 120 / 180s)
- Preview starts blank until you generate scenes; animated preview in 9:16, 16:9, or 1:1
- **HD-only export:** Full HD 1080p at 30fps or 60fps, high bitrate WebM
- **Audio included in the same file:** upload music/voiceover, record your voice, or generate AI narration
- Voice Studio: device voice picker for preview, plus AI narration voices (alloy, echo, fable, onyx, nova, shimmer) using your own OpenAI API key
- Watermark / logo: upload a logo or add text, choose position, size, and opacity — included in preview and export
- Flow / Veo prompts: one main prompt plus per-scene prompts for AI motion video
- Liquid Glass clean UI with subtle grid/fluid background, English only, fully responsive

## Privacy

Skill files, storylines, audio, and logos stay in your browser.
Projects are saved in local storage. Your API key, if you add one, is stored only on your device and is never included in project exports.
The only external request is to OpenAI when you generate AI narration with your own key.

## Use it

Open `index.html` in a browser, or visit the GitHub Pages site:
https://niothebiscuit.github.io/story-video-tool/

## Notes

- Video export records in real time: a 60-second video takes about 60 seconds to export.
- For Flow/Veo, keep each scene at 8 seconds or under — the tool can split longer scenes for you.
