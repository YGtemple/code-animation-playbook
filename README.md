<div align="right">

**[English](README.md)** · [简体中文](README.zh-CN.md)

</div>

# code-animation-playbook

Renders code animation to video — syntax highlighted, laid out, timed, with matching sound.

<sub>JavaScript · Python · `render.js` 46 KB</sub>

---

## What it does

Takes a code sequence and produces a frame-by-frame animation: characters appear in a chosen order, syntax highlighting stays consistent, and the timing can be driven by an audio cue sheet.

```
render.js            the renderer (46 KB)
render_frames.js     frame sequence output
timeline.js          timing model
sfx.py               sound generation
sfx_cues.json        cue sheet — which sound at which frame
metrics.py           timing and layout measurements
encode.sh            frame sequence to video
fonts/               bundled faces, so output is reproducible
```

## Two details that matter

**Fonts are bundled.** Rendering text without shipping the face means the output depends on whatever the machine has installed — different machines produce different widths, and the animation drifts. Shipping the font files is the only way to make the output reproducible.

**Timing is data, not code.** `timeline.js` reads the cue sheet rather than hard-coding offsets. Changing pacing means editing `sfx_cues.json`, not the renderer.

## Running

```bash
npm install
node render_frames.js      # writes a frame sequence
./encode.sh                # frame sequence to video
```

Sound:

```bash
python sfx.py
```

## Roadmap

See [ROADMAP.md](ROADMAP.md).

## License

MIT
