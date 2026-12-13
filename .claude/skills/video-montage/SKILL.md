---
name: video-montage
description: Edit and assemble videos with ffmpeg - montage of clips and photos, trimming, joining, adding background music, Arabic titles and captions/subtitles, intro/outro cards, slideshow videos from images, resizing for YouTube/Instagram/TikTok/WhatsApp (16:9, 9:16, 1:1), compressing, extracting audio. Use when a teacher asks for مونتاج, تقطيع فيديو, دمج مقاطع, فيديو من صور, إضافة موسيقى أو ترجمة, or to make a short lesson video from existing material. For animated videos built from code (motion graphics, animated explainers), use the remotion skills instead.
license: MIT
---

# Video montage with ffmpeg

Turn the teacher's clips, photos and audio into a finished video. Work on copies; never overwrite the originals.

## First steps

1. Check tools: `ffmpeg -version` and `ffprobe -version`. If missing, install (`apt-get install -y ffmpeg`, `brew install ffmpeg`, or `winget install ffmpeg`) after telling the teacher.
2. Inspect every input: `ffprobe -v error -show_entries format=duration:stream=codec_type,width,height,r_frame_rate -of compact <file>`.
3. Confirm only what is missing: target platform/aspect ratio, desired length, music (the teacher must supply it or choose royalty-free music; do not download copyrighted songs), title text.
4. Work in a project folder: `montage/<name>/` with `input/`, `work/`, `output/`.

## Target formats

| Use | Size | Notes |
|---|---|---|
| YouTube / projector | 1920x1080 (16:9) | 30 fps |
| Reels / TikTok / Shorts / WhatsApp status | 1080x1920 (9:16) | keep text inside the centre 80% |
| Square post | 1080x1080 | |

Final encode: `-c:v libx264 -preset medium -crf 20 -pix_fmt yuv420p -c:a aac -b:a 160k -movflags +faststart`.

## Recipes

Normalise each clip first, so concatenation never fails (same size, fps, audio):
```bash
ffmpeg -i in.mp4 -vf "scale=1920:1080:force_original_aspect_ratio=decrease,pad=1920:1080:(ow-iw)/2:(oh-ih)/2,fps=30,setsar=1" \
  -af "aresample=48000" -ac 2 -c:v libx264 -crf 20 -pix_fmt yuv420p -c:a aac work/clip1.mp4
```
(A clip with no audio: add `-f lavfi -i anullsrc=r=48000:cl=stereo -shortest` as a second input.)

Trim: `ffmpeg -ss 00:00:05 -to 00:00:20 -i work/clip1.mp4 -c:v libx264 -crf 20 -c:a aac work/clip1_cut.mp4`

Join (after normalising): write `list.txt` with lines `file 'clip1.mp4'`, then `ffmpeg -f concat -safe 0 -i list.txt -c copy output/joined.mp4`

Crossfade two clips (1 s at the 9 s mark of a 10 s first clip):
`-filter_complex "[0:v][1:v]xfade=transition=fade:duration=1:offset=9[v];[0:a][1:a]acrossfade=d=1[a]" -map "[v]" -map "[a]"`

Slideshow from photos (4 s each, gentle zoom):
```bash
ffmpeg -framerate 1/4 -pattern_type glob -i 'input/*.jpg' \
  -vf "scale=1920:1080:force_original_aspect_ratio=increase,crop=1920:1080,zoompan=z='min(zoom+0.0008,1.1)':d=120:s=1920x1080:fps=30" \
  -c:v libx264 -pix_fmt yuv420p work/slideshow.mp4
```

Background music under speech (music ducked to 15%, faded out):
`-filter_complex "[1:a]volume=0.15,afade=t=out:st=<end-3>:d=3[m];[0:a][m]amix=inputs=2:duration=first[a]" -map 0:v -map "[a]" -c:v copy`

Compress for WhatsApp/email: `-vf scale=-2:720 -crf 28 -preset slow`. Extract audio: `-vn -c:a libmp3lame -q:a 2 out.mp3`.

## Arabic text and captions (the part that usually breaks)

ffmpeg's `drawtext` does not shape Arabic reliably (letters come out disconnected and in the wrong order). Use subtitles rendered through libass, which shapes Arabic correctly:

1. Write captions as an `.ass` file (or `.srt`) in UTF-8. For a title card, one long-duration line is enough.
2. Use a font with Arabic glyphs installed on the machine (for example Noto Naskh Arabic, Noto Kufi Arabic, Cairo, Tajawal, Amiri); pass its folder with `fontsdir`.
3. Burn in: `ffmpeg -i in.mp4 -vf "subtitles=captions.ass:fontsdir=./fonts" -c:a copy out.mp4`
4. Keep captions short (max ~2 lines, ~42 characters a line), high contrast with an outline or a box (`BorderStyle=3` in ASS), and inside safe margins.
5. Check a frame: `ffmpeg -ss 5 -i out.mp4 -frames:v 1 check.png` and look at it to confirm the letters are joined and read right to left.

For captions from speech, transcribe with local Whisper if it is installed (`whisper in.mp4 --language Arabic --output_format srt`); otherwise ask the teacher before sending audio to any online service, especially if students appear or speak in the video.

## Before handing over

- Watch/inspect: duration as expected, audio present and in sync, no black frames at joins (check frames around each cut), Arabic text joined and correctly ordered.
- Deliver the file path, length, size, and a one-line list of what was done. Offer a vertical (9:16) version or a shorter teaser.
- Privacy: if children's faces or names appear, remind the teacher about the school's consent rules before posting publicly.
