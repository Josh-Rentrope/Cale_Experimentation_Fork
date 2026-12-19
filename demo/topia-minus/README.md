# Topia Minus · The Art of Subtraction

The 60-second film uses a deterministic 24 fps timeline, an original stereo score, local Topia fonts and logo, and Three.js r180. The MP4 exports are separate from this source package.

## Preview

Serve this folder on loopback with `python3 -m http.server 8090 --bind 127.0.0.1`. Visit http://127.0.0.1:8090/ in a WebGL 2 browser and click to play or pause. The audio clock drives the preview. Set a frame in the browser console with `renderAt(40.2)` while paused.

## Rebuild

Install Google Chrome and FFmpeg with libx264 and ffprobe. Use Python 3 with NumPy, SciPy, Playwright and Pillow. Run these commands in this folder.

```sh
python3 score.py
python3 render.py
python3 finish.py
python3 check.py
```

Edit titles and shot timing in film.js, the 3D sculpture and computer in sculpture.js, and the score in score.py. The score is generated from a fixed seed. Use `python3 render.py --width 960 --sample 15.5 18.8 23 40 52 59` for draft frames in qa/. The check decodes both exports, measures duration and file size, and creates qa/review-v2.jpg.

## Replay sources

The demos compress time. The first cut uses nt_sp_union4_50 on-policy G4 seed 73. The puzzle begins at index 0 with 3, 7, 7. Each new number is twice the sum of the preceding three, modulo 1,000,000,009. The second question changes the index to 12.

The second cut removes approximately 97% of expert channels and replaces the original lookup table. The core count is a 32K vocabulary estimate. The shell example comes from CLEAN_40L_STD. The four trivia questions and gate proof come from CLEAN_40L_RAGGED_PLE128. The file replay uses its normal tools run at temperature zero. The manual lookups are a separate help-menu run. The offline Mac build is a companion. The visual branches illustrate the proportions, not individual model parameters.

Three.js and typeface licenses ship alongside their files.
