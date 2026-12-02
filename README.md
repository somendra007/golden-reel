# 🎞️ Golden Reel

A vintage documentary-style intro maker that runs in your browser. Drop in your photos, type a title, and get a fast-cut golden film sequence: tilted, zooming shots, film grain, dust, scratches and light flashes, ending in a glitchy title reveal that settles into clean bold text.

**🔗 Live demo:** https://somendra007.github.io/golden-reel/

Single HTML file. No install, no build step, and your images never leave your device.

---

## ✨ Features

### Your photos, cut like a film
- Upload **one or many images** (click or drag & drop)
- Each shot gets a random tilt, zoom and pan, so more images = more variety
- Warm **golden color grade** with soft green edges, like old film stock
- Bright **light flash** on every cut and occasional vertical motion streaks
- Photos fade into a golden haze before the title lands
- A built-in sample image is shown until you add your own

### Animated title
- Letters arrive in **sliced, jittering pieces**, filled with your photos and a blue tint
- Pieces snap into place and the title turns into solid text
- Letter spacing slowly tightens for a cinematic finish
- Leave the title empty to get only the photo effect

### Old-film look
- Paper texture with frame-by-frame jitter
- Film grain, dust specks, hair scratches and light lines
- Vignette and subtle brightness flicker

### Output
- Three formats: **16:9** (YouTube), **9:16** (Reels / Shorts), **1:1** (posts)
- **1080p** or **720p** (smoother on slower computers)
- Timeline scrubber to preview any moment
- **Record mode:** fullscreen, controls hidden, start with one key

---

## 🎬 How to use

1. Open the [live demo](https://somendra007.github.io/golden-reel/).
2. Upload your images.
3. Type your title (up to 24 characters).
4. Adjust timing and look, then preview with **Play** or the scrubber.
5. Click **Record mode**, start your screen recorder, and press `Space`.
6. Stop recording when the effect ends.

---

## ⚙️ Settings

| Setting | Range | What it does |
|---------|-------|--------------|
| Total duration | 4–30 s | Length of the whole intro |
| Har shot ki length | 0.2–1.5 s | How long each photo stays before the next cut |
| Tilt | 0–2 | How much shots rotate and spin |
| Film grain | 0–2 | Strength of the grain |
| Dust & scratches | 0–2 | Amount of dust, hairs and light lines |
| Format | 16:9 / 9:16 / 1:1 | Output shape |
| Quality | 1080p / 720p | Canvas resolution |
| Start delay | 0–10 s | Wait after pressing Space in record mode |

---

## ⌨️ Shortcuts (record mode)

| Key | Action |
|-----|--------|
| `Space` or click | Start (or restart) the effect |
| `Esc` | Exit record mode |

---

## 🛠️ Tech stack

- Plain HTML, CSS and JavaScript, no libraries
- HTML5 Canvas 2D with blend modes for the color grade, grain and title effect
- Procedurally generated grain, paper texture and sample image
- Fonts: [Anton](https://fonts.google.com/specimen/Anton), [Inter](https://fonts.google.com/specimen/Inter) and [IBM Plex Mono](https://fonts.google.com/specimen/IBM+Plex+Mono) from Google Fonts

---

## 🔒 Privacy

Images are processed only inside your browser. Nothing is uploaded to any server.

---

## 💡 Tips

- Use 5–10 images for the most varied cuts.
- Record with **OBS Studio** or any screen recorder at the same resolution as your chosen quality.
- Choose **9:16** before entering record mode when making Reels or Shorts.
- If playback stutters, switch quality to **720p**.

---

## 📁 Project structure

```
golden-reel/
├── index.html   # The whole app
└── README.md
```

---

Made with ❤️ by [somendra007](https://github.com/somendra007)
