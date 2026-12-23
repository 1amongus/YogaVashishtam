# YogaVashishtam

Production site from approved mockup (Home/Journey/Sargas/Verses/Concepts/Chapters), mobile + desktop. GitHub Pages site for Yoga Vāsiṣṭha, Vairāgya Prakaraṇa sargas 1–18: verse player/playlist, Devanagari by default, top language dropdown (Devanagari/Hindi/Telugu/Kannada/Gujarati/IAST), search, progress (localStorage), speed/seek, continue listening.

Live (after Pages enabled): https://1amongus.github.io/YogaVashishtam/

## Audio (GCP generator)
Audio is NOT in git. `config.js` points to GCS:
`https://storage.googleapis.com/bhagvad-gita-learning-vagdhenu/yoga/sarath/sarga{SS}/yv{SS}-{VVV}.mp3`
When generator batch lands: upload MP3s to that pattern (or edit `audioPath`/`audioBase`), make objects public-read (or signed/CDN), set `audioReady:true`, commit. Verify CORS not needed for plain `<audio>` playback; public read is.

Note count: site data has 632 verses parsed from SanskritDocuments ITX (sarga counts 66,31,42,12,15,54,28,38,23,50,38,28,22,23,21,27,52,62). Generator shard reported 630 — reconcile IDs before flipping `audioReady` (likely invocation/unnumbered handling).

## Attribution
Chanting generated with Vāgdhenu (https://prathosh.in/vagdhenu/). Deeply grateful to Prof. Prathosh A P, IISc Bengaluru, for creating and openly sharing Vāgdhenu. Text: SanskritDocuments yogavAsiShTha18, personal study.

## Publish without Codespaces
Option A (web upload): github.com/1amongus/YogaVashishtam → Add file → Upload files → drag index.html, data.json, config.js, README.md, .nojekyll → Commit. Settings → Pages → Deploy from branch `main` / root.
Option B (local git): `git clone https://github.com/1amongus/YogaVashishtam.git`, copy files in, `git add . && git commit -m "Yoga Vasishtha site" && git push`, enable Pages as above.
Option C: unzip `YogaVashishtam-site.zip` and upload contents.

Rebuild data: `python3 -m venv .venv && .venv/bin/pip install indic-transliteration && .venv/bin/python build_data.py` (needs ITX source path in script).
