# CINEMATIC PROCEDURAL CODE-TO-VIDEO WORKFLOW BIBLE

```yaml
document: CINEMATIC_PROCEDURAL_CODE_TO_VIDEO_WORKFLOW_BIBLE
format: TOON_STRUCTURED_MARKDOWN
audience: coding agent (DeepSeek or any other) working alone in a sandbox
input: a script + a supplied voiceover. Nothing else is assumed.
output: a verified MP4 (vertical 1080x1920, 30 fps), 2.5D OR full 3D (one mode per film)
engine: three.js + headless Chrome + ffmpeg. No Blender, Unity, Unreal or Maya.
you_edit: src/film.js (data only). Everything else is tested code you extract unchanged.
loop: [UNDERSTAND, VISUALIZE, PLAN, DESIGN, IMPLEMENT, ANIMATE, INSPECT, DIAGNOSE, CORRECT, DELIVER]
absolute_rules:
  - never skip a stage of the loop
  - never state a technical fact you have not checked on this machine
  - never pass a quality gate that has an unresolved failure
```

## Table of contents

- Chapter 01 - Operating Philosophy and Agent Training
- Chapter 02 - Environment and Capability Audit
- Chapter 03 - Rendering Architecture and Technology Selection
- Chapter 04 - Script and Voiceover Intelligence
- Chapter 05 - Narrative Visualization and Art Direction
- Chapter 06 - Storyboarding and Shot Engineering
- Chapter 07 - 2.5D and Full 3D Scene Architecture
- Chapter 08 - Procedural Modeling Fundamentals
- Chapter 09 - Professional Character and Facial Construction
- Chapter 10 - Clothing, Hair, Props, Accessory Modeling
- Chapter 11 - Environment, Architecture, Terrain Modeling
- Chapter 12 - Topology, Geometry Integrity, Deformation
- Chapter 13 - Character Rigging and Biomechanics
- Chapter 14 - Human Motion, Emotion, Performance
- Chapter 15 - Cinematic Camera and Cinematography
- Chapter 16 - Materials, Textures, Lighting, Shaders
- Chapter 17 - Complete 72-Technique Implementation Library
- Chapter 18 - Reusable Asset and Component Architecture
- Chapter 19 - Software Engineering and Code Quality
- Chapter 20 - Performance, Cost, Production Optimization
- Chapter 21 - Rendering, Encoding, Validation, Recovery
- Chapter 22 - Operating Contract, Checklists, References
- Appendix A - Remaining technique-library files

## READ THIS FIRST (reading order)

You cannot hold this whole file in memory. Do not try. Read in this order:

1. This section and **chapter 22.1 Permanent Operating Contract** (copy it into your working instructions).
2. **Chapter 02**: audit the machine and extract the code with the extractor. You do not retype any code.
3. **Chapters 04, 05, 06**: turn the script into shots.
4. **Chapter 06.4** (the film file reference) while writing `src/film.js`.
5. **Chapter 21**: check, render, verify.
6. Every other chapter: open it only when a task or a failure sends you there (search for its number).

## DECISION TREE: what do I do now?

```yaml
I have a script and a voiceover:        chapter 02 -> 04 -> 05 -> 06 -> 21
check says FAIL:                        chapter 21.4 (failure table)
a picture looks wrong:                  chapter 21.5 (visual diagnosis table)
I need an effect (rain, fog, glow...):  chapter 17 coverage table -> the entry
I need a new pose or face:              chapter 14.3 / 09.6
I need a new set or prop:               chapter 11 / 10
I need a new character look:            chapter 09.5
rendering is too slow:                  chapter 20
three.js or Chrome is missing:          chapter 02.3 and 03.4
the user wants real photo faces, scanned humans, film-studio realism:  say this is not possible here (chapter 03.5)
```

## EXECUTIVE ARCHITECTURE

```yaml
data_in:     [script.txt, voice.wav]
timing:      tools/align.py -> data/lines.json, data/words.json, data/narration.wav   # audio duration is the timeline authority
story:       src/film.js  (shots, cameras, lights, acting keys, anchored to lines and words)
world:       sets.js (environments)  body.js + face.js (characters)  library.js (poses, faces)
time:        perform.js (pose of every bone as a pure function of t)  camera.js (camera as a pure function of t)
picture:     stage.js -> three.js WebGL -> look.js (lights, depth of field, grade, captions)
quality:     stage.validate() automatic checks  +  your eyes on contact sheets
video:       capture.mjs (per-shot MP4 segments, cached) -> ffmpeg concat + loudness -> film.mp4
gate:        tools/verify.mjs  (exit code 0 or you do not deliver)
```

## PRODUCTION FLOW

```text
script + voice
     |
     v
[audit machine] --fail--> STOP, report the blocker
     |
     v
[align audio] -> [beat sheet] -> [visual bible] -> [shot list] -> [continuity map]
                                                        |
                                                        v
                                                  write film.js
                                                        |
                                          +----> [capture.mjs check] --FAIL--+
                                          |             | OK                 |
                                          |             v                    |
                                          |      [shots sheet: LOOK] --bad---+
                                          |             | good               |
                                          +------ fix one cause <------------+
                                                        |
                                                        v
                                  [draft video] -> LOOK -> [final video] -> [verify.mjs] -> deliver
```

# Chapter 01 - Operating Philosophy and Agent Training

**Chapter card**

```yaml
CONCEPT: "a film is a program that returns one exact picture for any time t"
PURPOSE: "stop guessing and rework"
INPUTS: "user request, script, voiceover"
DECISION: "work through the ten stages in order"
ALGORITHM: "do a stage, check it, only then start the next"
ARCHITECTURE: "data (film.js) -> fixed kit -> frames -> checks"
IMPLEMENTATION: "follow 00 reading order, then the chapter for your stage"
INTEGRATION: "the contract in 22.1 binds every stage"
DIAGNOSTICS: "ask which stage the fault came from, repair there"
ACCEPTANCE: "every stage has an output you can point to"
```

```yaml
MODULE_01:
  what_you_learn: to reason about visual production before writing code
  why: most failed videos fail because the agent typed code before knowing what each frame must show
  problem: "make a video of this script" contains hundreds of hidden decisions
  decision: make every decision in writing first; code only records decisions
  procedure: run the 10-stage loop below; each stage has an output you can point to
  code: none in this module
  correct_result: for any second of the film you can say who is on screen, doing what, seen from where
  incorrect_result: you discover what a shot contains by rendering it
  detection: you cannot fill the shot fields of chapter 06.2 without looking at a render
  repair: return to the storyboard stage
  completion: [beat sheet written, visual bible written, every shot has all fields]
```

## 01.1 The ten-stage loop

| Stage | You do | Evidence that it is done | If you skip it |
|---|---|---|---|
| UNDERSTAND | read script, listen to timing, list what the viewer must understand | a one-sentence message + beat sheet | pictures that do not match words |
| VISUALIZE | choose one picture idea per beat | visual concept per beat | generic standing characters |
| PLAN | scenes, shots, assets, continuity | shot list + continuity map | jumps, missing props |
| DESIGN | palette, light, lens rules, character identity | visual bible | every shot looks like a different film |
| IMPLEMENT | set blocks and film.js | `check` runs without exceptions | - |
| ANIMATE | acting keys with intent and follow-through | contact sheet shows change inside shots | slideshow of poses |
| INSPECT | validator + look at the frames yourself | review images opened and examined | broken hands ship to the user |
| DIAGNOSE | name the single cause of each fault | written cause | random edits, new faults |
| CORRECT | change one cause, re-check | same check passes | - |
| DELIVER | final render, verify, report honestly | VERIFY OK + contact sheet | corrupt or silent file |

## 01.2 Principles (each has a DO and a DON'T)

| Principle | DO | DON'T |
|---|---|---|
| Time is an input | compute everything from `t` | use `Date.now`, `requestAnimationFrame` state, or "previous frame" values |
| Data over code | describe the film in `film.js` | write a new animation loop per shot |
| Meaningful motion | give every camera move and gesture a reason | move the camera at random "to feel cinematic" |
| Visible proof | open the review images | assume it looks right because it ran |
| One cause at a time | fix, re-check, then the next | change five numbers and hope |
| Honesty | say what was not tested | claim a check passed that you did not run |
| Reuse | call tested builders | retype geometry from memory |
| Fail loudly | unknown names throw errors | silently fall back to a default |

## 01.3 Diagnostic questions (answer before writing film.js)

1. What must the viewer understand at second 0, at the middle, and at the end?
2. Which single object or face is the subject of each shot?
3. What changes inside each shot (pose, face, camera, light)? If nothing changes, why is the shot there?
4. Which two neighbouring shots could confuse the viewer about where things are?
5. Which parts of the script cannot be shown with the available sets, poses and faces? Plan them now.

## 01.4 Self-assessment before production

```yaml
preconditions:  [audit printed AUDIT OK, align.py ran, example films pass `check`]
competency:     [I can name the 7 shot sizes, I know where times come from, I know what `check` does not catch]
acceptance:     [0 FAIL from check, every WARN looked at, verify.mjs prints VERIFY OK]
evidence:       [review/shots.jpg, review/final/contact.jpg, verify output pasted in the report]
```
`check` does NOT catch: ugly framing inside the safe area, hands intersecting the body, a face that does not match the words, dull light, a repetitive film. Only your eyes catch those.

# Chapter 02 - Environment and Capability Audit

```yaml
CONCEPT:        find out what this machine can really do before promising anything
PURPOSE:        no production step may rest on an assumed tool
INPUTS:         a sandbox shell
DECISION:       audit OK -> produce; audit fails -> fix that item or STOP and report
ALGORITHM:      [extract code, get three.js, run audit, run both example checks]
ARCHITECTURE:   one project folder; no global installs required
IMPLEMENTATION: extractor below + tools/vendor.mjs + tools/audit.mjs
INTEGRATION:    audit writes review/environment.json; quote its numbers, not remembered ones
DO:             record versions and the measured ms per frame
DON'T:          assume a GPU, WebGPU, internet, Blender or a paid library
DIAGNOSTICS:    the `blockers` list in the audit output
ACCEPTANCE:     "AUDIT OK" printed
```

## 02.1 Get the code out of this document

Save this as `extract.py` next to the document, then run it. Every code block that follows a `<!-- file: ... -->` marker is written to disk, byte for byte. Files split over several places are joined in part order.

~~~python
import pathlib, re, sys
doc = pathlib.Path(sys.argv[1]).read_text(encoding='utf-8')
out = pathlib.Path(sys.argv[2])
files = {}
pat = re.compile(r'^<!-- file: (\S+) part (\d+)/(\d+) -->\n(`{4})\w*\n(.*?)^\4$', re.M | re.S)
for m in pat.finditer(doc):
    files.setdefault(m[1], {})[int(m[2])] = (m[5], int(m[3]))
for name, parts in files.items():
    total = next(iter(parts.values()))[1]
    missing = [i for i in range(1, total + 1) if i not in parts]
    if missing:
        sys.exit(f'{name}: missing parts {missing} - the document copy is incomplete')
    target = out / name
    target.parent.mkdir(parents=True, exist_ok=True)
    target.write_text(''.join(parts[i][0] for i in range(1, total + 1)), encoding='utf-8')
print(f'wrote {len(files)} files to {out}')
~~~

```bash
python3 extract.py CINEMATIC_PROCEDURAL_CODE_TO_VIDEO_WORKFLOW_BIBLE.md project
cd project
node tools/vendor.mjs          # copies three.js from anywhere on this machine; needs no network
python3 tools/align.py script.txt --estimate     # demo timing
node tools/audit.mjs
node tools/capture.mjs check
node tools/capture.mjs check --film=film25
```
Expected: `AUDIT OK`, then twice `CHECK OK: 0 fail` (a few WARN lines about fast limbs are normal in the 3D example).

## 02.2 What was measured when this document was written

```yaml
machine:  {os: Ubuntu, cpu_cores: 2, ram_GB: 7.8, gpu: none}
tools:    {node: 22.23.5, python: 3.13, ffmpeg: 6.1.1, chrome: "for Testing 158", tsc: 7.0.2}
three:    r170   # newest release at research time was r187/r188; see 03.6
webgl:    "works headless through Mesa llvmpipe (CPU). WebGPU: no adapter, unusable. WebCodecs H.264: supported."
speed:    "about 0.6-0.8 s per 1080x1920 frame; 1.6 s with depth of field; about 0.36 s at 540x960"
tested:   "13.6 s demo exported at 540x960 and passed all 12 checks of verify.mjs. A full-size film export was NOT run."
```
Your machine may differ. Your audit output wins over this table.

## 02.3 If three.js is not found

1. `node tools/vendor.mjs /path/to/node_modules/three` if you know a copy.
2. Otherwise `npm install three` then `node tools/vendor.mjs node_modules/three`.
3. If the network refuses: STOP. Tell the user package access is blocked and ask them to allow package installs. Never write your own imitation of three.js and never invent a CDN file.

**File `tools/vendor.mjs`**

<!-- file: tools/vendor.mjs part 1/1 -->
````js
// node tools/vendor.mjs [path-to-a-three-package]  -> copies the needed three.js files into ./vendor (no network).
import fs from 'node:fs';
import path from 'node:path';
import { execSync } from 'node:child_process';
import { fileURLToPath } from 'node:url';

const ROOT = path.resolve(path.dirname(fileURLToPath(import.meta.url)), '..');
const ADDONS = ['environments/RoomEnvironment.js', 'postprocessing/Pass.js', 'postprocessing/EffectComposer.js', 'postprocessing/RenderPass.js',
  'postprocessing/ShaderPass.js', 'postprocessing/MaskPass.js', 'postprocessing/UnrealBloomPass.js', 'postprocessing/OutputPass.js',
  'shaders/CopyShader.js', 'shaders/LuminosityHighPassShader.js', 'shaders/OutputShader.js'];

/** A usable source is a three npm package (build/ + examples/jsm/) or another project's vendor folder. */
function layout(dir) {
  for (const [core, addons] of [['build', 'examples/jsm'], ['.', 'addons']]) {
    if (fs.existsSync(path.join(dir, core, 'three.module.js')) && ADDONS.every((a) => fs.existsSync(path.join(dir, addons, a))))
      return { core: path.join(dir, core), addons: path.join(dir, addons) };
  }
  return null;
}
const found = () => {
  const given = process.argv[2];
  const out = execSync("find / -name three.module.js \\( -path '*/vendor/*' -o -path '*/node_modules/three/build/*' \\) 2>/dev/null || true", { maxBuffer: 1e7 }).toString().split('\n').filter(Boolean);
  const dirs = [given, ...out.map((f) => (f.includes('/build/') ? path.resolve(f, '../..') : path.dirname(f)))].filter(Boolean);
  return dirs.map((d) => ({ d, l: layout(d) })).find((x) => x.l && path.resolve(x.d) !== path.join(ROOT, 'vendor'));
};
const src = found();
if (!src) {
  console.error('NO THREE.JS FOUND. Try: npm pack three  (or npm i three), then run: node tools/vendor.mjs node_modules/three\nIf the network refuses, STOP and tell the user. Never write a fake three.js.');
  process.exit(1);
}
const V = path.join(ROOT, 'vendor');
fs.mkdirSync(V, { recursive: true });
for (const f of ['three.module.js', 'three.core.js']) if (fs.existsSync(path.join(src.l.core, f))) fs.copyFileSync(path.join(src.l.core, f), path.join(V, f)); // three.core.js exists from r172
for (const a of ADDONS) { fs.mkdirSync(path.join(V, 'addons', path.dirname(a)), { recursive: true }); fs.copyFileSync(path.join(src.l.addons, a), path.join(V, 'addons', a)); }
const code = fs.readFileSync(path.join(V, fs.existsSync(path.join(V, 'three.core.js')) ? 'three.core.js' : 'three.module.js'), 'utf8');
console.log(`vendored three r${code.match(/(?:REVISION\s*=\s*|const t=)["'](\d+)/)?.[1] ?? '?'} from ${src.d}`);
````

**File `tools/audit.mjs`**

<!-- file: tools/audit.mjs part 1/1 -->
````js
// node tools/audit.mjs   -> what this machine can really do. Run FIRST. Writes review/environment.json.
import { execSync } from 'node:child_process';
import fs from 'node:fs';
import os from 'node:os';
import path from 'node:path';
import { ROOT, CHROME, openPage } from './browser.mjs';

const tryRun = (cmd) => { try { return execSync(cmd, { stdio: ['ignore', 'pipe', 'ignore'] }).toString().trim(); } catch { return null; } };
const env = {
  node: process.versions.node, python: tryRun('python3 --version'), ffmpeg: tryRun('ffmpeg -version')?.split('\n')[0] ?? null,
  chrome: CHROME ? tryRun(`"${CHROME}" --version`) : null, cpus: os.cpus().length, ramGB: +(os.totalmem() / 2 ** 30).toFixed(1),
  gpu: fs.existsSync('/dev/dri') ? 'device present' : 'none', three: fs.existsSync(path.join(ROOT, 'vendor/three.module.js')),
  libx264: !!tryRun('ffmpeg -hide_banner -encoders | grep libx264'), loudnorm: !!tryRun('ffmpeg -hide_banner -filters | grep loudnorm'),
};
const blockers = [];
if (+env.node.split('.')[0] < 22) blockers.push('Node 22 or newer is required (built-in WebSocket).');
if (!env.ffmpeg) blockers.push('ffmpeg is missing.');
if (env.ffmpeg && !env.libx264) blockers.push('ffmpeg has no libx264 encoder.');
if (!env.chrome) blockers.push('No Chrome/Chromium. Set CHROME=/path/to/chrome.');
if (!env.three) blockers.push('vendor/three.module.js is missing: copy it from an installed "three" package (see the workflow document, chapter 02).');
if (!blockers.length) {
  try {
    const page = await openPage('');
    await page.ev('KIT.draw(0.5)');
    const t0 = Date.now(); for (let i = 1; i <= 5; i++) await page.ev(`KIT.frame(${i * 0.4}, 0.9)`);
    env.msPerFrame = Math.round((Date.now() - t0) / 5);
    env.webgl = JSON.parse(await page.ev('JSON.stringify(KIT.stats())')).renderer;
    env.estimateMinutesFor60s = +((env.msPerFrame * 60 * 30) / 60000).toFixed(1);
    page.close();
  } catch (e) { blockers.push('WebGL render failed: ' + String(e.message || e).split('\n')[0]); }
}
env.blockers = blockers;
fs.mkdirSync(path.join(ROOT, 'review'), { recursive: true });
fs.writeFileSync(path.join(ROOT, 'review/environment.json'), JSON.stringify(env, null, 1));
console.log(JSON.stringify(env, null, 1));
console.log(blockers.length ? 'AUDIT FAILED' : 'AUDIT OK');
process.exit(blockers.length ? 1 : 0);
````

# Chapter 03 - Rendering Architecture and Technology Selection

**Chapter card**

```yaml
INPUTS: "audit result"
DECISION: "Three.js in headless Chrome plus ffmpeg; fallback flags and software GL in 03.4"
ALGORITHM: "for each frame: set t, render, capture, pipe to ffmpeg"
ARCHITECTURE: "see the executive diagram and 19.1"
IMPLEMENTATION: "tools/browser.mjs, tools/capture.mjs, src/main.js"
INTEGRATION: "main.js exposes the page functions that capture.mjs calls"
DO: "audit first"
DON'T: "switch renderer in the middle of a job"
DIAGNOSTICS: "read the webgl string and the error line from audit.mjs"
ACCEPTANCE: "AUDIT OK with no blockers"
```

```yaml
MODULE_09:
  what_you_learn: how rendering code is arranged so any frame can be drawn alone
  why: resumable rendering, correct sync and cheap fixes all depend on it
  problem: live-animation code draws frames in order and cannot be re-rendered partly
  decision: frame = f(t); video = frames for t = n/fps; audio muxed once at the end
  procedure: build once -> for each t set all values -> draw -> read pixels -> pipe to ffmpeg
  code: stage.js render(t), capture.mjs video()
  correct_result: frame 300 is identical whether rendered first or last
  incorrect_result: frames differ after resuming a render
  detection: render the same t twice in two runs and compare the JPEGs
  repair: remove stored per-frame state; bake simulations once per shot
  completion: [no Math.random, no clocks, no accumulation in update paths]
```

## 03.1 Primary architecture

```yaml
CONCEPT:        a web page is the renderer; a script asks it for one frame at a time
PURPOSE:        real 3D with no desktop 3D program
how_pixels:     three.js WebGLRenderer -> canvas -> 2D compositing (vignette, captions) -> JPEG
timeline:       "seconds derived from audio; t = frame / fps"
encoding:       "JPEG stream -> ffmpeg libx264 yuv420p, one segment per shot"
audio_sync:     "shots and keys are anchored to words; narration muxed once, loudnorm -14 LUFS"
why_chosen:     [works without GPU, no licence cost, deterministic, one language for both modes]
control:        "Chrome DevTools protocol over the built-in Node WebSocket; no Puppeteer needed"
```

## 03.2 Rejected options

| Option | Why not here |
|---|---|
| Blender or game engines | forbidden by the brief and usually not installed |
| Remotion | needs npm downloads; free only for individuals and companies of up to 3 people, otherwise a company licence |
| WebGPU renderer | `navigator.gpu` gave no adapter on the test machine |
| Canvas2D drawings only | cannot give real camera angles, parallax or shading |
| AI image/video generation | not available in the sandbox; output cannot be controlled frame by frame |

## 03.3 2.5D or 3D: one decision, per film

```yaml
choose_2.5d_when: [flat illustrated look wanted, storytelling with readable faces, layered backgrounds, camera mostly front-facing]
choose_3d_when:   [orbits, low/high angles beyond 25 degrees, depth is the point, realistic light]
switch:           "FILM.mode = '2.5d' | '3d'. Same characters, poses, cameras."
2.5d_means:       "real 3D characters with toon shading and ink outline, standing among flat cards at different depths"
never:            mix the two modes inside one film
```

## 03.4 Fallback architecture

```yaml
fallback_A:
  when: Chrome starts but WebGL fails
  do: CHROME_FLAGS="--use-gl=angle --use-angle=swiftshader" node tools/audit.mjs   # same code, software GL
  tested: yes, audit passed with these flags on the test machine
fallback_B:
  when: too slow for the deadline
  do: [set FILM.width 720 and FILM.height 1280, set fps 24, remove camera.dof]
  changes: softer picture and less smooth motion; tell the user
no_browser_at_all:
  result: this kit cannot render. STOP and report. Do not substitute still images and call it a video.
```

## 03.5 What is unrealistic here (say so before starting)

Photoreal humans, film-studio skin and hair, motion capture quality, large crowds with individual acting, full fluid or cloth simulation, lip sync to exact phonemes, long films at high resolution in a few minutes. The kit produces stylised characters.

## 03.6 Version notes (check your revision)

```yaml
r170:        version used and tested for this document
r182+:       PCFSoftShadowMap deprecated on WebGLRenderer (PCFShadowMap became soft); look.js selects by THREE.REVISION
r186+:       PCFSoftShadowMap removed for WebGPURenderer (not used here)
r172+:       the build is split: three.module.js imports three.core.js; vendor.mjs copies both
not_tested:  the kit was NOT run on anything other than r170. After vendoring a newer revision run audit, check and tools/gallery.mjs.
chrome:      automatic SwiftShader fallback is deprecated (Chrome 130+ announcements); browser.mjs passes --enable-unsafe-swiftshader
```

## 03.7 Capture harness (the deterministic frame controller)

**File `index.html`**

<!-- file: index.html part 1/1 -->
````html
<!doctype html>
<html lang="en">
<meta charset="utf-8">
<title>kit</title>
<style>html,body{margin:0;background:#000}canvas{display:block;height:100vh;width:auto;margin:auto}</style>
<canvas id="cv" width="1080" height="1920"></canvas>
<script type="importmap">{"imports":{"three":"./vendor/three.module.js","three/addons/":"./vendor/addons/"}}</script>
<script type="module" src="src/main.js"></script>
</html>
````

**File `src/main.js`**

<!-- file: src/main.js part 1/1 -->
````js
// @ts-check
// Boot: load the narration timing and the film, expose window.KIT for tools/capture.mjs.
import { createStage } from './stage.js';

const KIT = (window['KIT'] = { ready: false, bootError: '' });
const json = async (f) => { const r = await fetch(f); if (!r.ok) throw new Error(`cannot load ${f} (run tools/align.py first)`); return r.json(); };

try {
  const q = new URLSearchParams(location.search);
  const { FILM } = await import(`./${q.get('film') || 'film'}.js`);
  const lines = await json('data/lines.json'), words = await json('data/words.json');
  if (q.has('draft')) { FILM.width = 540; FILM.height = 960; }
  const canvas = /** @type {HTMLCanvasElement} */ (document.getElementById('cv'));
  const stage = createStage(FILM, { lines: lines.lines, words, duration: lines.duration }, canvas);
  await document.fonts.ready;
  Object.assign(KIT, {
    ready: true, duration: stage.duration, fps: stage.fps, width: stage.width, height: stage.height,
    shots: stage.shots.map((s) => ({ id: s.id, start: +s.start.toFixed(3), end: +s.end.toFixed(3), note: s.note || '' })),
    draw: (t) => stage.render(t),
    frame: (t, quality = 0.92) => { stage.render(t); return canvas.toDataURL('image/jpeg', quality); },
    validate: (step) => stage.validate(step),
    catalog: (kind, names, cols) => stage.catalog(kind, names, cols),
    stats: () => stage.stats(),
  });
  if (!q.has('capture')) { // live preview in a normal browser
    const t0 = performance.now(), loop = () => { stage.render(((performance.now() - t0) / 1000) % stage.duration); requestAnimationFrame(loop); };
    loop();
  }
} catch (e) {
  KIT.bootError = String(e && e.stack ? e.stack : e);
  console.error(KIT.bootError);
}
````

**File `tools/browser.mjs`**

<!-- file: tools/browser.mjs part 1/1 -->
````js
// Headless Chrome through the DevTools protocol. No npm packages; needs Node 22+.
import { spawn } from 'node:child_process';
import http from 'node:http';
import fs from 'node:fs';
import os from 'node:os';
import path from 'node:path';
import { fileURLToPath } from 'node:url';

export const ROOT = path.resolve(path.dirname(fileURLToPath(import.meta.url)), '..');
export const sleep = (ms) => new Promise((r) => setTimeout(r, ms));
export const CHROME = [process.env.CHROME, '/usr/bin/google-chrome', '/usr/bin/google-chrome-stable', '/usr/bin/chromium', '/usr/bin/chromium-browser', '/snap/bin/chromium',
  '/Applications/Google Chrome.app/Contents/MacOS/Google Chrome', 'C:/Program Files/Google/Chrome/Application/chrome.exe'].find((p) => p && fs.existsSync(p));

const MIME = { '.html': 'text/html', '.js': 'text/javascript', '.mjs': 'text/javascript', '.json': 'application/json', '.jpg': 'image/jpeg', '.png': 'image/png', '.wav': 'audio/wav' };
function serve() {
  return new Promise((res) => {
    const srv = http.createServer((req, r) => {
      const f = path.join(ROOT, decodeURIComponent(req.url.split('?')[0]).replace(/^\/$/, '/index.html'));
      if (!f.startsWith(ROOT) || !fs.existsSync(f) || fs.statSync(f).isDirectory()) { r.writeHead(404); r.end(); return; }
      r.writeHead(200, { 'Content-Type': MIME[path.extname(f)] || 'application/octet-stream', 'Cache-Control': 'no-store' });
      fs.createReadStream(f).pipe(r);
    });
    srv.listen(0, '127.0.0.1', () => res(srv));
  });
}

/** Open <file>?capture=1<query> and wait for window.<global>.ready. Returns { ev, logs, close }. */
export async function openPage(query = '', { file = 'index.html', global = 'KIT' } = {}) {
  if (!CHROME) throw new Error('No Chrome/Chromium found. Set CHROME=/path/to/chrome');
  const srv = await serve();
  const prof = fs.mkdtempSync(path.join(os.tmpdir(), 'kit-chrome-'));
  const chrome = spawn(CHROME, ['--headless=new', '--remote-debugging-port=0', `--user-data-dir=${prof}`, '--no-first-run', '--no-default-browser-check',
    '--hide-scrollbars', '--ignore-gpu-blocklist', '--enable-unsafe-swiftshader', ...(process.getuid?.() === 0 ? ['--no-sandbox'] : []),
    '--disable-background-timer-throttling', '--disable-renderer-backgrounding',
    ...(process.env.CHROME_FLAGS ? process.env.CHROME_FLAGS.split(' ') : []), 'about:blank'], { stdio: 'ignore' });
  const close = () => { chrome.kill('SIGKILL'); srv.close(); setTimeout(() => { try { fs.rmSync(prof, { recursive: true, force: true }); } catch {} }, 200); };
  let port;
  for (let i = 0; i < 200 && !port; i++) { try { port = fs.readFileSync(path.join(prof, 'DevToolsActivePort'), 'utf8').split('\n')[0].trim(); } catch { await sleep(100); } }
  if (!port) { close(); throw new Error('Chrome did not start'); }
  const url = `http://127.0.0.1:${srv.address().port}/${file}?capture=1${query}`;
  const target = await (await fetch(`http://127.0.0.1:${port}/json/new?${encodeURIComponent(url)}`, { method: 'PUT' })).json();
  const ws = new WebSocket(target.webSocketDebuggerUrl);
  await new Promise((res, rej) => { ws.onopen = res; ws.onerror = rej; });
  let id = 0; const pending = new Map(), logs = [];
  ws.onmessage = (e) => {
    const m = JSON.parse(e.data);
    if (m.id && pending.has(m.id)) { const p = pending.get(m.id); pending.delete(m.id); m.error ? p.rej(new Error(m.error.message)) : p.res(m.result); }
    else if (m.method === 'Runtime.exceptionThrown') logs.push('EXCEPTION ' + (m.params.exceptionDetails.exception?.description || m.params.exceptionDetails.text));
    else if (m.method === 'Runtime.consoleAPICalled' && ['error', 'warning'].includes(m.params.type)) logs.push(m.params.type.toUpperCase() + ' ' + m.params.args.map((a) => a.value ?? a.description).join(' '));
  };
  const send = (method, params = {}) => new Promise((res, rej) => { const i = ++id; pending.set(i, { res, rej }); ws.send(JSON.stringify({ id: i, method, params })); });
  const ev = async (expr) => {
    const x = await send('Runtime.evaluate', { expression: expr, returnByValue: true, awaitPromise: true });
    if (x.exceptionDetails) throw new Error(x.exceptionDetails.exception?.description || x.exceptionDetails.text);
    return x.result.value;
  };
  await send('Runtime.enable');
  for (let i = 0; ; i++) {
    const st = await ev(`window.${global} ? (${global}.bootError ? "ERR:" + ${global}.bootError : ${global}.ready) : false`).catch(() => false);
    if (st === true) break;
    if (typeof st === 'string') { close(); throw new Error('The page failed to load:\n' + st.slice(4)); }
    if (i > 1200) { close(); throw new Error('Timed out waiting for the page\n' + logs.join('\n')); }
    await sleep(100);
  }
  return { ev, logs, close: () => { try { ws.close(); } catch {} close(); } };
}
export const dataUrl = (d) => Buffer.from(d.slice(d.indexOf(',') + 1), 'base64');
export const save = (file, d) => { fs.mkdirSync(path.dirname(path.resolve(file)), { recursive: true }); fs.writeFileSync(file, dataUrl(d)); };
````

# Chapter 04 - Script and Voiceover Intelligence

**Chapter card**

```yaml
DECISION: "real word timing from the supplied audio; estimates only for planning"
ARCHITECTURE: "script.txt + voice file -> align.py -> data/words.json -> time anchors"
INTEGRATION: "film.js anchors shots to lines and words"
```

```yaml
MODULE_02:
  what_you_learn: to turn words and audio into a timed plan
  why: the voiceover is the clock; pictures that drift from words look broken
  problem: you cannot hear the file; you can only measure it
  decision: one line of script.txt per sentence or clause; times are estimated per word inside a line
  procedure: [split script, run align.py, read lines.json, mark beats, build inventories]
  code: tools/align.py
  correct_result: total duration equals the audio; line starts sit on real pauses
  incorrect_result: captions run ahead or lag
  detection: compare lines.json starts with pauses from `ffmpeg -af silencedetect`
  repair: put line breaks where the speaker really pauses; hand-edit lines.json and words.json if needed
  completion: [timeline, beat sheet, inventories]
```

## 04.1 Procedure

```yaml
CONCEPT:        line timing is measured from pauses; word timing inside a line is a proportional estimate
PURPOSE:        anchor shots and acting to speech
INPUTS:         [script.txt (the exact narrated words), voice file]
ALGORITHM:      detect silences -> match them to line boundaries -> spread words by length
IMPLEMENTATION: python3 tools/align.py script.txt voice.wav
DO:             keep the supplied narration untouched; use its full duration
DON'T:          generate, replace, speed up or cut narration
DIAGNOSTICS:    print data/lines.json and read every start/end; a line shorter than 0.4 s is suspicious
ACCEPTANCE:     duration in lines.json equals ffprobe duration of the audio (0.1 s)
limits:         "word times are estimates (about 0.1-0.3 s error). Do not promise exact lip sync."
```

**File `tools/align.py`**

<!-- file: tools/align.py part 1/1 -->
````python
#!/usr/bin/env python3
"""Turn script + voiceover into the timeline the film is anchored to. Standard library + ffmpeg only.

  python3 tools/align.py script.txt voice.wav     # one narration sentence or clause per line
  python3 tools/align.py script.txt --estimate    # no audio yet: 2.6 words per second

Writes data/lines.json, data/words.json and (with audio) data/narration.wav.
Line boundaries are matched to real pauses; word times inside a line are proportional estimates.
"""
import json, os, re, subprocess, sys

def run(cmd):
    p = subprocess.run(cmd, capture_output=True, text=True)
    if p.returncode != 0:
        sys.exit(p.stderr[-800:])
    return p

def silences(path, noise_db=-35, min_len=0.12):
    err = run(['ffmpeg', '-hide_banner', '-i', path, '-af', f'silencedetect=noise={noise_db}dB:d={min_len}', '-f', 'null', '-']).stderr
    starts = [float(x) for x in re.findall(r'silence_start: (-?[\d.]+)', err)]
    ends = [float(x) for x in re.findall(r'silence_end: ([\d.]+)', err)]
    return [(max(0.0, s), e) for s, e in zip(starts, ends)]

def main():
    if len(sys.argv) != 3:
        sys.exit(__doc__)
    script, audio = sys.argv[1], sys.argv[2]
    lines = [l.strip() for l in open(script, encoding='utf-8') if l.strip()]
    if not lines:
        sys.exit('script is empty')
    weight = lambda w: len(re.sub(r'\W', '', w)) + 2.5
    os.makedirs('data', exist_ok=True)
    if audio == '--estimate':
        t, spans = 0.2, []
        for l in lines:
            d = max(0.9, len(l.split()) / 2.6)
            spans.append([(t, t + d)])
            t += d + 0.35
        duration = round(t + 0.4, 3)
    else:
        run(['ffmpeg', '-y', '-loglevel', 'error', '-i', audio, '-ac', '1', '-ar', '48000', '-c:a', 'pcm_s16le', 'data/narration.wav'])
        duration = float(run(['ffprobe', '-v', 'error', '-show_entries', 'format=duration', '-of', 'csv=p=0', 'data/narration.wav']).stdout)
        sil = silences('data/narration.wav')
        voiced, t = [], 0.0
        for s, e in sil:
            if s - t > 0.03:
                voiced.append((t, s))
            t = e
        if duration - t > 0.03:
            voiced.append((t, duration))
        if not voiced:
            sys.exit('no speech found: check the audio file')
        total = sum(b - a for a, b in voiced)
        pauses, acc = [], 0.0              # (position on the voiced clock, pause length, index of next voiced part)
        for i, (a, b) in enumerate(voiced[:-1]):
            acc += b - a
            pauses.append((acc, voiced[i + 1][0] - b, i + 1))
        wl = [sum(weight(w) for w in l.split()) for l in lines]
        expected = [total * sum(wl[:k]) / sum(wl) for k in range(1, len(lines))]
        n, m = len(expected), len(pauses)
        if m < n:
            sys.exit(f'only {m} pauses for {n + 1} lines: join some script lines, then run again')
        # choose n pauses, in order, closest to where each line should end (longer pauses preferred)
        INF = float('inf')
        cost = [[INF] * m for _ in range(n)]
        back = [[0] * m for _ in range(n)]
        for k in range(n):
            best, arg = (0.0, -1) if k == 0 else (INF, -1)
            for j in range(m):
                if k > 0 and j > 0 and cost[k - 1][j - 1] < best:
                    best, arg = cost[k - 1][j - 1], j - 1
                cost[k][j] = best + (pauses[j][0] - expected[k]) ** 2 - 1.5 * min(pauses[j][1], 1.0)
                back[k][j] = arg
        picks = []
        if n:
            j = min(range(m), key=lambda x: cost[n - 1][x])
            for k in range(n - 1, -1, -1):
                picks.append(j)
                j = back[k][j]
            picks.reverse()
        cuts = [0] + [pauses[j][2] for j in picks] + [len(voiced)]
        spans = [voiced[cuts[i]:cuts[i + 1]] for i in range(len(lines))]
    out_lines, out_words = [], []
    for i, (text, parts) in enumerate(zip(lines, spans)):
        out_lines.append({'i': i, 'text': text, 'start': round(parts[0][0], 3), 'end': round(parts[-1][1], 3)})
        words = text.split()
        total = sum(b - a for a, b in parts)
        wsum, acc = sum(weight(w) for w in words), 0.0
        def clock(u):
            for a, b in parts:
                if u <= b - a:
                    return a + u
                u -= b - a
            return parts[-1][1]
        for w in words:
            a = clock(total * acc / wsum)
            acc += weight(w)
            out_words.append({'w': w, 'line': i, 's': round(a, 3), 'e': round(clock(total * acc / wsum - 0.01), 3)})
    json.dump({'duration': round(duration, 3), 'lines': out_lines}, open('data/lines.json', 'w'), indent=1)
    json.dump(out_words, open('data/words.json', 'w'), indent=1)
    print(f'duration {duration:.2f}s, {len(lines)} lines')
    for l in out_lines:
        print(f"  line {l['i']}: {l['start']:7.2f} - {l['end']:7.2f}  {l['text']}")

if __name__ == '__main__':
    main()
````

**File `script.txt`**

<!-- file: script.txt part 1/1 -->
````text
Just a normal evening on a normal rooftop.
Then Leo saw it.
And his brain left the building.
Mara, meanwhile, was not impressed.
He recovered. Mostly.
Victory, obviously!
````

## 04.2 Beat sheet (fill this table, one row per line)

| # | time | words | what the viewer must understand | emotion | picture idea | change inside the shot |
|---|---|---|---|---|---|---|
| 0 | 0.0-3.5 | Evening on a normal rooftop. | where and who | calm | wide, he walks in | walk, camera cranes down |
| 1 | 3.5-5.4 | Leo saw it. | something happened | shock | low angle | step back, eyes wide |
| 2 | 5.4-8.1 | And his brain left the building. | he loses it | panic | tilted close-up | face distorts, hands to cheeks |

## 04.3 Inventories (write all five before building)

```yaml
characters:  [name, preset, what never changes (hair, jacket colour), where first seen]
environments: [set name, light preset, objects the story touches]
props:       [object, who touches it, shot numbers]
effects:     [effect, technique id from chapter 17, shot numbers]
text:        [captions are automatic; list any other on-screen word]
```
If a prop or place does not exist in the kit, decide now: build it (chapters 10, 11) or change the picture idea. Do not leave it for later.

# Chapter 05 - Narrative Visualization and Art Direction

**Chapter card**

```yaml
CONCEPT: "decide what the viewer sees and feels before any geometry"
PURPOSE: "each sentence gets a picture that adds meaning"
INPUTS: "beats from chapter 04"
DECISION: "one mode, one palette, one visual idea per beat"
ALGORITHM: "beat -> meaning -> subject -> action -> feeling -> framing"
ARCHITECTURE: "visual bible (written) feeds the shot list"
IMPLEMENTATION: "palette and set names become values in film.js"
INTEGRATION: "chapter 06 turns each idea into a shot"
DIAGNOSTICS: "cover the narration: does the picture still tell the event?"
ACCEPTANCE: "no beat without a planned picture"
```

```yaml
MODULE_03:
  what_you_learn: to direct - pick what the viewer sees and why
  why: correct code with weak pictures is still a failed video
  problem: the default result is two people standing in the middle
  decision: one idea, one subject, one change per shot
  procedure: [write the message, choose style rules, assign a colour script, sketch shots in words]
  code: COLOR_SCRIPT (technique T32), LIGHTS in look.js
  correct_result: muted contact sheet still tells the story
  incorrect_result: all thumbnails look the same
  detection: put the shots sheet side by side; identical size and angle twice in a row
  repair: change size by at least two steps or angle by at least 30 degrees
  completion: [visual bible filled, identity rule written]
```

## 05.1 Visual design bible (copy and fill)

```yaml
mode: 2.5d | 3d
message: "<one sentence>"
palette: {sky: "", ground: "", accent: "", character_colours_must_differ_from_background: true}
light_presets_used: [day|golden|dusk|night|indoor|studio]   # at most 3
grades: {beat_name: calm|wonder|danger|loss}
lens_rule: "wide 30-40 mm feel, portraits 45-70"
camera_rule: "static or one slow move per shot; a move must reveal, follow, approach or retreat"
identity: {leo: "curly dark hair, brown jacket, cream shirt", mara: "black bob, red jacket"}
forbidden: [primitive stand-ins, floating parts, random shake, noise to hide geometry, box-only rooms]
```

## 05.2 Identity rule

A character keeps the same preset in every shot. Clothes change only if the story says so. `FILM.cast` is the only place a preset is chosen.

## 05.3 From words to pictures

| The words say | Show | Camera |
|---|---|---|
| a place or time | the place, character small in it | wide or xwide, slow move |
| a discovery | the face changing | push in, or low angle |
| panic, confusion | tilted close face, symbols (sweat, gloom) | closeup, roll 6-10, hand 0.5 |
| defeat, sadness | slumped pose, space around | high angle (el 20-35), slow pull back |
| confidence, victory | open pose, chest up | low angle (el -8 to -13) |
| a relationship | both in frame or over the shoulder | cowboy, sx offset, dof |
| a number or object | the object large | ecu or closeup on the object |

DO make the first shot understandable without sound. DON'T illustrate every noun; illustrate the change.

# Chapter 06 - Storyboarding and Shot Engineering

**Chapter card**

```yaml
ARCHITECTURE: "shot list -> cast keys and camera keys in film.js"
IMPLEMENTATION: "src/film.js and src/film25.js show both forms"
INTEGRATION: "check reads the same shot objects the renderer draws"
DO: "change size or angle clearly between neighbour shots"
DON'T: "move the camera without a reason from the script"
DIAGNOSTICS: "shots sheet: look for repeats, hidden faces, cut heads"
```

```yaml
CONCEPT:        a shot is one camera setup over one time range with one purpose
PURPOSE:        decide everything before code
INPUTS:         [beat sheet, visual bible]
DECISION:       new shot when the subject, place or idea changes; minimum 0.8 s, typical 1.5-4 s
ALGORITHM:      beats -> shots -> fields -> continuity check -> film.js
ACCEPTANCE:     every shot has every field; validator accepts the film file
```

## 06.2 Shot fields (all mandatory in your plan)

```yaml
shot:
  id: s03
  narration_interval: "line 2 (5.4-8.1 s)"
  purpose: "show he has lost control"
  subject: leo face
  position: "[0,0], facing camera"
  environment_state: "rooftop, night, lamps on"
  camera_position_orientation: "az -16, el -4, size closeup"
  lens: 60
  movement: "slow push from h 0.68 to 0.5, roll -6 to -10"
  composition: "eyes on the upper third, captions below chin"
  depth: "dof 0.6, city soft"
  lighting: night
  assets: [leo, rooftop]
  action: "shock then hands to cheeks"
  emotion: "shock -> distorted"
  start_pose: shockBack      # must equal the previous shot's end pose unless time passed
  end_pose: cheeks
  primary_motion: "hands rise"
  secondary_motion: "sweat drop, gloom lines, blink"
  effects: []
  continuity: "same jacket, stands where he stopped in s02"
  validation_frames: [start, middle, end]
```

## 06.3 Continuity map and line of action

```yaml
map: "one row per shot: each character's position, facing, held object, face at end"
rule_180: "draw a line between two talking characters; keep every camera az on one side of it"
screen_direction: "if Leo walks left-to-right, keep it until a shot shows him turn"
match: "start of a shot repeats the end pose and position of the previous shot with the same character"
```
Actors do not carry over between shots by themselves: each shot's first key states pose and position.

## 06.4 The film file (the only file you edit)

```yaml
FILM:  {mode: "3d|2.5d", fps: 30, width: 1080, height: 1920, cast: {name: preset}, shots: []}
preset: [leo, mara, sam]
anchor: ["1.2", "{line: 2, off: -0.1}", "{word: 'saw', line: 1, edge: 'start'}", "{end: true, off: -1}"]   # lines count from 0
shot:  {id, note, at, set, light, camera, actors, fadeIn, fadeOut, flash, grade: ["#ffaa66", 0.25]}
set:   [studio, rooftop, room, park, cards]
light: [day, golden, dusk, night, indoor, studio]
camera:
  size: [xwide, wide, full, cowboy, medium, closeup, ecu]
  "on": "character name or [x,y,z]"
  values: {h: "frame height in metres", az: "degrees around subject", el: "degrees up(+)/down(-)", lens: mm, roll: deg, sx: "shift subject right", sy: "shift subject up", hand: "0..1 handheld", dof: "0..1"}
  move: {to: {any camera value}, ease: name, moveDur: s, moveDelay: s}
actors: "name: [key, key, ...]  - a key means: AT THIS TIME START CHANGING TO THIS. First key = starting state."
key:
  timing: {at: anchor, after: "seconds after previous key", dur: s, ease: [linear,in,out,inout,back,antic,spring]}
  body:   {pose: name, channels: {lRaise: 90}, pos: [x,z], facing: deg, turnDur: s, walkTo: [x,z], jump: metres}
  face:   {face: name, faceMod: {}, faceDur: s, look: "camera | name | [x,y,z] | null", idle: "0..1"}
coordinates: "metres; y up; character faces +Z at facing 0; its LEFT is +X; facing +90 = faces +X; camera az 0 looks toward -Z"
```
A misspelled field or name stops the program with the list of valid names. That is intended.

### Typed contract

**File `types.d.ts`**

<!-- file: types.d.ts part 1/1 -->
````ts
// The shape of a film. `tsc -p jsconfig.json` checks src/film.js against this file.
export type Anchor = number | { line: number; edge?: 'start' | 'end'; off?: number } | { word: string; line?: number; edge?: 'start' | 'end'; off?: number } | { end: true; off?: number };
export type SizeName = 'xwide' | 'wide' | 'full' | 'cowboy' | 'medium' | 'closeup' | 'ecu';
export type EaseName = 'linear' | 'in' | 'out' | 'inout' | 'back' | 'antic' | 'spring';
export type LightName = 'day' | 'golden' | 'dusk' | 'night' | 'indoor' | 'studio';
export type SetName = 'studio' | 'rooftop' | 'room' | 'park' | 'cards';
export type Subject = string | [number, number, number];
export interface CameraMove { size?: SizeName; on?: Subject | null; part?: 'body' | 'waist' | 'chest' | 'head' | 'eyes' | 'feet'; h?: number; az?: number; el?: number; lens?: number; roll?: number; sx?: number; sy?: number; hand?: number; dof?: number }
export interface Camera extends CameraMove { to?: CameraMove; ease?: EaseName; moveDur?: number; moveDelay?: number }
export interface ActorKey {
  at?: Anchor; after?: number; t?: number;
  pose?: string; face?: string; faceMod?: Record<string, unknown>; channels?: Record<string, number | string>;
  dur?: number; ease?: EaseName; faceDur?: number; faceEase?: EaseName;
  pos?: [number, number]; facing?: number; turnDur?: number; walkTo?: [number, number]; jump?: number;
  look?: 'camera' | string | [number, number, number] | null; idle?: number;
}
export interface Shot {
  id: string; note?: string; at?: Anchor; set: SetName | { name: SetName; [option: string]: unknown }; light?: LightName;
  camera?: Camera; actors?: Record<string, ActorKey[]>; fadeIn?: number; fadeOut?: number; flash?: number; grade?: string;
}
export interface Film { title?: string; mode?: '3d' | '2.5d'; fps?: number; width?: number; height?: number; cast: Record<string, string>; shots: Shot[] }
````

**File `jsconfig.json`**

<!-- file: jsconfig.json part 1/1 -->
````json
{
  "compilerOptions": { "strict": true, "noImplicitAny": false, "checkJs": true, "allowJs": true, "noEmit": true, "module": "es2022", "target": "es2022", "moduleResolution": "bundler", "skipLibCheck": true, "types": [] },
  "files": ["types.d.ts", "src/film.js"]
}
````

**File `three-shim.d.ts`**

<!-- file: three-shim.d.ts part 1/1 -->
````ts
// three.js ships without types here (@types/three cannot be installed offline). This keeps tsc quiet about it.
declare module 'three';
declare module 'three/addons/*';
````

`tsc -p jsconfig.json` (when TypeScript is installed) checks film.js before any rendering.

### Reference example, 3D

**File `src/film.js`**

<!-- file: src/film.js part 1/1 -->
````js
// @ts-check
// THE ONLY FILE YOU EDIT FOR A NEW VIDEO. Data only: shots, cameras, lights and acting keys.
// This is the reference example. Every time is tied to the narration, never typed as seconds.
/** @type {import('../types').Film} */
export const FILM = {
  mode: '3d',
  fps: 30,
  cast: { leo: 'leo', mara: 'mara' },
  shots: [
    { id: 's01', note: 'establish: Leo walks in', set: 'rooftop', light: 'dusk', fadeIn: 0.3,
      camera: { size: 'wide', on: [0, 1.0, 0], az: -18, el: 12, lens: 35, to: { az: -4, el: 3, size: 'full' } },
      actors: { leo: [{ pos: [-1.5, -0.2], facing: 90, pose: 'relaxed' }, { after: 0.1, walkTo: [0, 0], dur: 2.0, facing: 0 }] } },
    { id: 's02', note: 'low angle: he sees it', at: { line: 1, off: -0.1 }, set: 'rooftop', light: 'dusk',
      camera: { size: 'cowboy', on: 'leo', az: 14, el: -11, lens: 34, sy: -0.06, to: { size: 'medium', el: -7 } },
      actors: { leo: [{ pos: [0, 0], pose: 'relaxed', face: 'huh', look: [1.6, 3.2, 3] },
        { at: { word: 'saw', off: -0.1 }, pose: 'shockBack', face: 'shock', ease: 'antic', dur: 0.55, look: 'camera' }] } },
    { id: 's03', note: 'dutch close-up: brain leaves', at: { line: 2, off: -0.12 }, set: 'rooftop', light: 'night',
      camera: { size: 'closeup', on: 'leo', az: -16, el: -4, lens: 60, roll: -6, sy: 0.08, dof: 0.6, to: { size: 'closeup', h: 0.5, roll: -10 }, hand: 0.5 },
      actors: { leo: [{ pos: [0, 0], pose: 'shockBack', face: 'shock', look: 'camera' }, { after: 0.5, face: 'distorted', faceDur: 0.35, pose: 'cheeks', dur: 0.5 }] } },
    { id: 's04', note: 'orbit: Mara is not impressed', at: { line: 3, off: -0.1 }, set: 'rooftop', light: 'golden',
      camera: { size: 'cowboy', on: 'mara', az: -38, el: 4, lens: 55, to: { az: 2, size: 'medium' } },
      actors: { mara: [{ pos: [0.1, 0], facing: -8, pose: 'stand', face: 'bored' }, { after: 0.25, pose: 'crossed', face: 'sarcastic', look: 'camera' }],
        leo: [{ pos: [-1.3, -1.4], facing: 40, pose: 'cover', face: 'scared' }] } },
    { id: 's05', note: 'over her shoulder: he recovers', at: { line: 4, off: -0.1 }, set: 'rooftop', light: 'golden',
      camera: { size: 'cowboy', on: 'leo', az: -7, el: 5, lens: 60, sx: 0.2, dof: 0.5 },
      actors: { leo: [{ pos: [0, -0.3], facing: -12, pose: 'slouch', face: 'embarrassed', look: 'mara' },
        { at: { word: 'mostly', off: -0.15 }, pose: 'hips', face: 'confident', ease: 'back', dur: 0.6, look: 'camera' }],
        mara: [{ pos: [-0.52, 1.0], facing: 155, pose: 'crossed', face: 'bored' }] } },
    { id: 's06', note: 'victory jump', at: { line: 5, off: -0.12 }, set: 'rooftop', light: 'golden', flash: 0.18,
      camera: { size: 'full', on: [0, 1.15, 0], h: 2.7, az: 8, el: -9, lens: 30, to: { h: 2.4, el: -13 }, ease: 'out', hand: 0.3 },
      actors: { leo: [{ pos: [0, 0], pose: 'crouch', face: 'determined' },
        { after: 0.12, pose: 'cheer', face: 'triumph', jump: 0.42, dur: 0.9, ease: 'out' }] } },
  ],
};
````

### Reference example, 2.5D

**File `src/film25.js`**

<!-- file: src/film25.js part 1/1 -->
````js
// @ts-check
// 2.5D example: toon surfaces, ink outlines, layered cards, a camera that travels sideways and pushes in.
// In 2.5D keep camera `az` within -25..25 (flat layers look thin beyond that). Run with --film=film25
/** @type {import('../types').Film} */
export const FILM = {
  mode: '2.5d',
  fps: 30,
  cast: { sam: 'sam', mara: 'mara' },
  shots: [
    { id: 'a01', note: 'track sideways across the layers', set: 'cards', light: 'day', fadeIn: 0.3,
      camera: { size: 'wide', on: [0, 1.1, 0], az: -16, el: 6, lens: 40, to: { az: 6, size: 'full' } },
      actors: { sam: [{ pos: [-1.3, 0], facing: 90, pose: 'relaxed' }, { after: 0.1, walkTo: [0, 0], dur: 2.0, facing: 0 }] } },
    { id: 'a02', note: 'push in: surprise', at: { line: 1, off: -0.1 }, set: 'cards', light: 'day',
      camera: { size: 'medium', on: 'sam', az: 10, el: -4, lens: 45, to: { size: 'closeup' } },
      actors: { sam: [{ pos: [0, 0], pose: 'relaxed', face: 'thinking' },
        { after: 0.4, pose: 'shockBack', face: 'surprised', ease: 'antic', dur: 0.55, look: 'camera' }] } },
    { id: 'a03', note: 'two-shot: she answers', at: { line: 3, off: -0.1 }, set: 'cards', light: 'golden',
      camera: { size: 'full', on: [0, 1.05, 0], h: 2.8, az: 12, el: 3, lens: 50, to: { az: -8 } },
      actors: { sam: [{ pos: [-0.38, 0], facing: 25, pose: 'shrug', face: 'confused', look: 'mara' }],
        mara: [{ pos: [0.42, 0], facing: -25, pose: 'hips', face: 'smug', look: 'sam' }, { after: 0.8, pose: 'explain', face: 'happy' }] } },
    { id: 'a04', note: 'low angle: agreement', at: { line: 5, off: -0.12 }, set: 'cards', light: 'golden',
      camera: { size: 'full', on: [0, 1.15, 0], h: 2.9, az: -6, el: -8, lens: 32, to: { h: 2.6 } },
      actors: { sam: [{ pos: [-0.38, 0], facing: 10, pose: 'relaxed', face: 'normal' }, { after: 0.15, pose: 'victory', face: 'excited', ease: 'inout', dur: 0.85 }],
        mara: [{ pos: [0.42, 0], facing: -10, pose: 'relaxed', face: 'proud' }, { after: 0.3, pose: 'point', face: 'laugh', look: 'camera' }] } },
  ],
};
````

The narration for both examples has 6 lines, so anchors use lines 0-5. With your own script, rewrite every anchor.

# Chapter 07 - 2.5D and Full 3D Scene Architecture

**Chapter card**

```yaml
INTEGRATION: "both modes share rig, poses, faces and camera solver; only materials, outlines and set layers differ"
```

```yaml
CONCEPT:        "scene = set + cast + light rig + camera + 2D overlay"
PURPOSE:        same code path for both modes
INPUTS:         FILM, timing
DECISION:       mode (chapter 03.3)
ALGORITHM:      [build cast once, cache sets by their settings, per frame: pick shot, set camera, pose actors, apply light, draw, overlay]
ARCHITECTURE:   stage.js is the only module that knows all others
IMPLEMENTATION: src/stage.js
DO:             keep one scene graph; toggle visibility between shots
DON'T:          create geometry or materials inside render(t)
DIAGNOSTICS:    KIT.stats(); geometry and texture counts must not grow between frames
ACCEPTANCE:     both example films pass check
```

## 07.1 Scene graph

```text
scene
 |- light rig (sun + rim + hemisphere + sky dome + environment + fog)
 |- set group      (one per distinct set spec, only the current one visible)
 |- character root (one per cast member)
      |- bones -> skinned torso, limbs, hands, shoes
      |- head bone -> head group (skull, hair, eyes, brows, mouth, marks)
camera (PerspectiveCamera)
2D canvas on top: grade, vignette, flash, fade, captions
```

## 07.2 2.5D engineering

```yaml
layers_far_to_near: [sky gradient, clouds, ridge far, ridge near, houses, trees, GROUND WITH CHARACTERS, foreground grass]
depth_cues: [parallax (T33), aerial tint (T34), size, overlap, soft contact shadow]
materials: "MeshToonMaterial (3 tone steps) + inverted-hull outline"
camera: "az within -25..25, el -10..15; move by az/size changes so layers slide"
lighting: "one key, one fill; presets apply to characters; flat cards are unlit on purpose"
failure: {card_edge_visible: "widen the card", looks_flat: "add a near foreground layer and move the camera"}
```

## 07.3 3D engineering

```yaml
materials: PBR (MeshStandardMaterial) with environment
camera: any angle above the floor
sets: closed enough that no camera sees an empty edge (skyline or walls behind)
shadows: 1536 px map, box +-3.2 m around the focus point
depth_of_field: only in shots that need it
```

## 07.4 The stage (integration of everything)

**File `src/stage.js`**

<!-- file: src/stage.js part 1/1 -->
````js
// @ts-check
// Builds the world from a film description and draws ANY moment of it: render(t). Also the automatic QA.
import * as THREE from 'three';
import { resolveTime, clamp, DEG } from './core.js';
import { makeCharacter } from './body.js';
import { Performer } from './perform.js';
import { solveCamera, placeCamera, SIZES } from './camera.js';
import { makeRenderer, materialFactory, addOutline, makeLightRig, makeLens, finish, lightByName } from './look.js';
import { buildSet } from './sets.js';
import { geometryProblems } from './geo.js';
import { FACES, POSES, faceByName, poseByName } from './library.js';

const FILM_KEYS = ['mode', 'fps', 'width', 'height', 'cast', 'shots', 'title'];
const SHOT_KEYS = ['id', 'at', 'set', 'light', 'camera', 'actors', 'fadeIn', 'fadeOut', 'flash', 'grade', 'note'];
const ACTOR_KEYS = ['at', 'after', 't', 'pose', 'face', 'faceMod', 'channels', 'dur', 'ease', 'faceDur', 'faceEase', 'pos', 'facing', 'turnDur', 'walkTo', 'jump', 'look', 'idle'];
const CAM_KEYS = ['size', 'on', 'part', 'h', 'az', 'el', 'lens', 'roll', 'sx', 'sy', 'hand', 'dof', 'to', 'ease', 'moveDur', 'moveDelay'];
function only(obj, allowed, where) { for (const k of Object.keys(obj)) if (!allowed.includes(k)) throw new Error(`${where}: unknown field "${k}". Allowed: ${allowed.join(', ')}`); }

export function createStage(film, timing, canvas) {
  only(film, FILM_KEYS, 'film');
  const mode = film.mode || '3d';
  if (mode !== '3d' && mode !== '2.5d') throw new Error('film.mode must be "3d" or "2.5d"');
  const W = film.width || 1080, H = film.height || 1920;
  canvas.width = W; canvas.height = H;
  const out = canvas.getContext('2d');
  const gl = document.createElement('canvas');
  const renderer = makeRenderer(gl, W, H);
  const scene = new THREE.Scene(), camera = new THREE.PerspectiveCamera(40, W / H, 0.05, 400);
  const rig = makeLightRig(renderer, scene);
  const lens = makeLens(renderer, scene, camera, W, H);
  const env = materialFactory(mode);

  // ---- cast: each character is built once and re-used in every shot
  const cast = {};
  for (const [id, preset] of Object.entries(film.cast || {})) {
    const ch = makeCharacter(preset, env.mat, env.flat, id);
    if (mode === '2.5d') addOutline(ch);
    ch.root.visible = false; scene.add(ch.root); cast[id] = ch;
  }
  const sets = new Map();
  const getSet = (spec) => {
    const key = JSON.stringify(spec);
    if (!sets.has(key)) { const s = buildSet(env, spec); s.group.visible = false; scene.add(s.group); sets.set(key, s); }
    return sets.get(key);
  };

  // ---- shots: resolve every anchor to seconds, check names now rather than during the render
  if (!film.shots?.length) throw new Error('film.shots is empty');
  const shots = film.shots.map((s, i) => {
    const where = `shot ${s.id || i}`;
    only(s, SHOT_KEYS, where); only(s.camera || {}, CAM_KEYS, where + ' camera'); only((s.camera || {}).to || {}, CAM_KEYS, where + ' camera.to');
    lightByName(s.light || 'day');
    return { ...s, id: s.id || `s${String(i + 1).padStart(2, '0')}`, start: i === 0 ? 0 : resolveTime(s.at, timing) };
  });
  shots.forEach((s, i) => { s.end = shots[i + 1] ? shots[i + 1].start : timing.duration; if (!(s.end > s.start)) throw new Error(`shot ${s.id} has no length (start ${s.start}, end ${s.end}): shots must be in time order`); });
  for (const s of shots) {
    s.set3 = getSet(s.set || 'studio');
    s.perf = {};
    for (const [id, list] of Object.entries(s.actors || {})) {
      if (!cast[id]) throw new Error(`shot ${s.id}: actor "${id}" is not in film.cast`);
      const keys = list.map((k, j) => {
        only(k, ACTOR_KEYS, `shot ${s.id} actor ${id} key ${j}`);
        if (k.pose) poseByName(k.pose); if (k.face) faceByName(k.face);
        const t = j === 0 ? s.start : k.after !== undefined ? s.start + k.after : resolveTime(k.at, timing);
        return { ...k, t };
      }).sort((a, b) => a.t - b.t);
      s.perf[id] = new Performer(cast[id], keys, timing.duration);
      s.perf[id].bakeFeet(s.start, s.end);
    }
  }

  const shotAt = (t) => { let s = shots[0]; for (const x of shots) if (t >= x.start - 1e-6) s = x; return s; };

  /** Pose everything for time t. Returns what was done, so the checks can inspect it. */
  function update(t) {
    const shot = shotAt(t);
    for (const s of sets.values()) s.group.visible = s === shot.set3;
    const ids = Object.keys(shot.perf), states = {};
    for (const [id, ch] of Object.entries(cast)) ch.root.visible = ids.includes(id);
    for (const id of ids) states[id] = shot.perf[id].state(t);
    const point = (on, part) => {
      if (Array.isArray(on)) return new THREE.Vector3(on[0], on[1], on[2]);
      if (on === 'group') { const v = new THREE.Vector3(); ids.forEach((id) => v.add(shot.perf[id].anchor(states[id], part))); return v.multiplyScalar(1 / Math.max(1, ids.length)); }
      const id = on ?? ids[0];
      if (id === undefined) return new THREE.Vector3(0, 1, 0);
      if (!shot.perf[id]) throw new Error(`shot ${shot.id}: camera points at "${id}", who is not in this shot`);
      return shot.perf[id].anchor(states[id], part);
    };
    const cam = solveCamera(shot.camera || {}, t, shot, point, W / H);
    placeCamera(camera, cam, t);
    const lookPoint = (name) => (name === 'camera' ? camera.position.clone() : Array.isArray(name) ? point(name) : point(name, 'head'));
    for (const id of ids) shot.perf[id].apply(states[id], t, { lookPoint });
    scene.updateMatrixWorld(); // raycasts and checks need current world matrices even when nothing is drawn
    const focus = point(shot.camera?.on, 'body'); focus.y = 0.9;
    rig.apply(shot.light || 'day', focus, Math.atan2(camera.position.x - cam.target.x, camera.position.z - cam.target.z) / DEG);
    shot.set3.update(t);
    return { shot, cam, states };
  }

  function render(t) {
    t = clamp(t, 0, timing.duration - 1e-4);
    const { shot, cam } = update(t);
    lens(cam.dist, cam.dof);
    const fade = Math.max(shot.fadeIn ? 1 - (t - shot.start) / shot.fadeIn : 0, shot.fadeOut ? 1 - (shot.end - t) / shot.fadeOut : 0);
    const flash = shot.flash ? clamp(1 - (t - shot.start) / shot.flash) * 0.9 : 0;
    finish(out, gl, { w: W, h: H, t, words: timing.words, fade: clamp(fade), flash, grade: shot.grade || null });
  }

  // ---------------------------------------------------------------- automatic QA
  function validate(step = 1 / 15) {
    const found = new Map();
    const report = (level, shot, t, msg) => { const key = level + shot + msg; if (found.has(key)) found.get(key).count++; else found.set(key, { level, shot, t: +t.toFixed(2), msg, count: 1 }); };
    const seen = new Set();
    scene.traverse((o) => { if (o.isMesh && o.geometry && !seen.has(o.geometry)) { seen.add(o.geometry); for (const p of geometryProblems(o.geometry, o.parent?.name || o.type)) report('FAIL', '-', 0, p); } });
    const ray = new THREE.Raycaster(), v = new THREE.Vector3();
    for (const shot of shots) {
      if (shot.end - shot.start < 0.8) report('WARN', shot.id, shot.start, `shot is only ${(shot.end - shot.start).toFixed(2)}s long; a viewer needs 0.8s or more`);
      const prev = {};
      for (let t = shot.start + 1e-4; t < shot.end; t += step) {
        const { states, cam } = update(t);
        for (const [id, st] of Object.entries(states)) {
          const ch = cast[id], B = ch.bones, now = { planted: st.planted, feet: {}, q: {} };
          for (const s of ['l', 'r']) now.feet[s] = B[s + 'Foot'].getWorldPosition(new THREE.Vector3());
          for (const [n, b] of Object.entries(B)) { now.q[n] = b.quaternion.clone(); if (!Number.isFinite(b.quaternion.x + b.position.y)) report('FAIL', shot.id, t, `${id}: bone ${n} is NaN`); }
          const p = prev[id];
          for (const s of ['l', 'r']) {
            const side = s === 'l' ? 'left' : 'right';
            if (st.planted[s] && now.feet[s].y > 0.085 * ch.scale + 0.035) report('FAIL', shot.id, t, `${id}: ${side} foot cannot reach the floor (hips too high for this stance)`);
            if (p && p.planted[s] && st.planted[s] && Math.hypot(now.feet[s].x - p.feet[s].x, now.feet[s].z - p.feet[s].z) > 0.012) report('FAIL', shot.id, t, `${id}: planted ${side} foot is sliding`);
          }
          if (p && t - shot.start > 0.15) for (const n of ['hips', 'chest', 'head', 'lArm', 'rArm', 'lFore', 'rFore', 'lThigh', 'rThigh']) {
            const deg = now.q[n].angleTo(p.q[n]) / DEG / (step * 30);
            if (deg > 24) report('WARN', shot.id, t, `${id}: ${n} turns ${deg.toFixed(0)} degrees per frame (looks like a pop: raise dur)`);
          }
          prev[id] = now;
          // ---- framing: is the subject's face where a viewer can see it?
          const subject = Array.isArray(shot.camera?.on) ? null : shot.camera?.on === 'group' ? id : shot.camera?.on ?? Object.keys(states)[0];
          const head = B.head.getWorldPosition(v).clone().add(new THREE.Vector3(0, 0.14 * ch.scale, 0));
          const nd = head.clone().project(camera);
          const moving = !!(shot.camera?.to && (shot.camera.to.on !== undefined || shot.camera.to.size || shot.camera.to.part));
          if (subject === id && !moving) {
            const size = shot.camera?.size || 'full', part = shot.camera?.part || SIZES[size].part;
            if (part !== 'feet' && (Math.abs(nd.x) > 0.9 || nd.y > 0.92 || nd.y < -0.9 || nd.z > 1)) report('FAIL', shot.id, t, `${id}: face is out of frame (screen x ${nd.x.toFixed(2)}, y ${nd.y.toFixed(2)})`);
            else if (nd.y < -0.46) report('WARN', shot.id, t, `${id}: face sits behind the captions`);
            const faceDist = camera.position.distanceTo(head), dir = head.clone().sub(camera.position).normalize();
            ray.set(camera.position, dir);
            const hit = ray.intersectObjects(shot.set3.occluders, false)[0];
            if (hit && hit.distance < faceDist - 0.15) report('FAIL', shot.id, t, `${id}: face is hidden behind scenery`);
            // another actor in front of the face (approximated by spheres on head, chest and hips)
            for (const other of Object.keys(states)) {
              if (other === id) continue;
              for (const [bone, radius] of [['head', 0.15], ['chest', 0.17], ['hips', 0.15]]) {
                const c = cast[other].bones[bone].getWorldPosition(new THREE.Vector3());
                if (bone === 'head') c.y += 0.12;
                const along = c.clone().sub(camera.position).dot(dir);
                if (along > 0 && along < faceDist - 0.2 && ray.ray.distanceToPoint(c) < radius * cast[other].scale) report('FAIL', shot.id, t, `${id}: face is hidden behind ${other} (change camera az or sx)`);
              }
            }
            const side = Math.abs(head.clone().project(camera).x);
            if (size !== 'ecu' && side > 0.78 && side <= 0.9) report('WARN', shot.id, t, `${id}: head is close to the side edge (move actors together, use a wider size or sx)`);
            const top = head.clone(); top.y += 0.13 * ch.scale;
            if (size !== 'ecu' && size !== 'closeup' && top.project(camera).y > 0.99) report('WARN', shot.id, t, `${id}: top of the head is cut off (lower sy or use a wider size)`);
          }
        }
        if (cam.pos.y < 0.11) report('FAIL', shot.id, t, 'camera is below the floor');
      }
    }
    return [...found.values()];
  }

  /** Contact sheet of every face or pose in the library, rendered on a studio floor. */
  function catalog(kind, names, cols = 6) {
    const lib = kind === 'faces' ? FACES : POSES;
    names = names || Object.keys(lib);
    const id = Object.keys(cast)[0], ch = cast[id];
    const tw = 270, th = kind === 'faces' ? 300 : 430;
    const sheet = document.createElement('canvas'); sheet.width = cols * tw; sheet.height = Math.ceil(names.length / cols) * th;
    const c = sheet.getContext('2d'); c.fillStyle = '#222'; c.fillRect(0, 0, sheet.width, sheet.height);
    for (const s of sets.values()) s.group.visible = false;
    const studio = getSet('studio'); studio.group.visible = true;
    for (const [k, x] of Object.entries(cast)) x.root.visible = k === id;
    names.forEach((name, i) => {
      const key = kind === 'faces' ? { t: 0, face: name, idle: 0 } : { t: 0, pose: name, idle: 0 };
      const perf = new Performer(ch, [key], 1); perf.blinks = []; perf.bakeFeet(0, 1);
      const st = perf.state(0.5);
      let point = (on, part) => perf.anchor(st, part), spec;
      perf.apply(st, 0.37, {});
      if (kind === 'faces') spec = { size: 'closeup', h: 0.66, az: 12, lens: 70, sy: 0 };
      else {
        scene.updateMatrixWorld();
        const box = new THREE.Box3();
        for (const bone of Object.values(ch.bones)) box.expandByPoint(bone.getWorldPosition(new THREE.Vector3()));
        box.expandByScalar(0.17);
        const c3 = box.getCenter(new THREE.Vector3()), size = box.getSize(new THREE.Vector3());
        point = () => c3;
        spec = { size: 'full', h: Math.max(2.3, size.y * 1.12, Math.hypot(size.x, size.z) / ((W / H) * 0.82)), az: 28, el: 4, lens: 60 };
      }
      const cam = solveCamera(spec, 0, { start: 0, end: 1 }, point, W / H);
      placeCamera(camera, cam, 0);
      perf.apply(st, 0.37, { lookPoint: () => camera.position });
      rig.apply('studio', new THREE.Vector3(0, 0.9, 0), 12);
      renderer.setRenderTarget(null); renderer.render(scene, camera);
      const sw = kind === 'faces' ? W : W * 0.86, sh = sw * th / tw, x = (i % cols) * tw, y = Math.floor(i / cols) * th;
      c.drawImage(gl, (W - sw) / 2, (H - sh) / 2, sw, sh, x, y, tw, th);
      c.fillStyle = 'rgba(0,0,0,0.7)'; c.fillRect(x, y, tw, 30); c.fillStyle = '#fff'; c.font = '700 20px sans-serif'; c.textAlign = 'center'; c.textBaseline = 'middle'; c.fillText(name, x + tw / 2, y + 16);
    });
    return sheet.toDataURL('image/jpeg', 0.9);
  }

  const stats = () => ({ ...renderer.info.render, geometries: renderer.info.memory.geometries, textures: renderer.info.memory.textures, renderer: (() => { const g = renderer.getContext(), d = g.getExtension('WEBGL_debug_renderer_info'); return d ? g.getParameter(d.UNMASKED_RENDERER_WEBGL) : 'unknown'; })(), three: THREE.REVISION });
  return { render, update, validate, catalog, stats, shots, duration: timing.duration, fps: film.fps || 30, width: W, height: H };
}
````

**File `src/core.js`**

<!-- file: src/core.js part 1/1 -->
````js
// @ts-check
// Pure helpers. No three.js, no DOM, no clocks, no Math.random: same input -> same output.

export const clamp = (v, a = 0, b = 1) => Math.min(b, Math.max(a, v));
export const lerp = (a, b, u) => a + (b - a) * u;
export const smooth = (u) => { const x = clamp(u); return x * x * (3 - 2 * x); };
export const DEG = Math.PI / 180;

/** Easing curves. u in 0..1. Unknown names throw, so a typo can never silently become "linear". */
export const EASE = {
  linear: (u) => u,
  in: (u) => u * u * u,
  out: (u) => 1 - (1 - u) ** 3,
  inout: (u) => (u < 0.5 ? 4 * u * u * u : 1 - (-2 * u + 2) ** 3 / 2),
  /** overshoots the target by about 10% then returns: arrivals that need weight */
  back: (u) => 1 + 2.70158 * (u - 1) ** 3 + 1.70158 * (u - 1) ** 2,
  /** first moves slightly AWAY from the target (anticipation), then overshoots a little */
  antic: (u) => { const c = 1.70158 * 1.525;
    return u < 0.5 ? ((2 * u) ** 2 * ((c + 1) * 2 * u - c)) / 2 : ((2 * u - 2) ** 2 * ((c + 1) * (2 * u - 2) + c) + 2) / 2; },
  /** damped spring: fast arrival, two visible settles. Ends exactly on the target. */
  spring: (u) => (u >= 1 ? 1 : 1 - Math.exp(-6 * u) * Math.cos(u * Math.PI * 3) * (1 - u)),
};
export function ease(name, u) {
  const f = EASE[name];
  if (!f) throw new Error(`Unknown ease "${name}". Valid: ${Object.keys(EASE).join(', ')}`);
  return u <= 0 ? 0 : u >= 1 ? 1 : f(u);
}

/** Seeded random generator (mulberry32). Build all variation from this, never Math.random. */
export function rng(seed) {
  let a = seed >>> 0;
  return () => {
    a = (a + 0x6d2b79f5) >>> 0;
    let t = Math.imul(a ^ (a >>> 15), 1 | a);
    t = (t + Math.imul(t ^ (t >>> 7), 61 | t)) ^ t;
    return ((t ^ (t >>> 14)) >>> 0) / 4294967296;
  };
}
export function hashStr(s) { let h = 2166136261; for (let i = 0; i < s.length; i++) h = Math.imul(h ^ s.charCodeAt(i), 16777619); return h >>> 0; }

const lattice = (x, y, seed) => {
  let h = Math.imul(x | 0, 374761393) ^ Math.imul(y | 0, 668265263) ^ Math.imul(seed | 0, 1442695041);
  h = Math.imul(h ^ (h >>> 13), 1274126177);
  return ((h ^ (h >>> 16)) >>> 0) / 4294967296;
};
/** Value noise in 0..1, smooth, seeded. */
export function noise2(x, y, seed = 1) {
  const xi = Math.floor(x), yi = Math.floor(y), fx = smooth(x - xi), fy = smooth(y - yi);
  return lerp(lerp(lattice(xi, yi, seed), lattice(xi + 1, yi, seed), fx),
    lerp(lattice(xi, yi + 1, seed), lattice(xi + 1, yi + 1, seed), fx), fy);
}
export const noise1 = (x, seed = 1) => noise2(x, 0.37, seed);
export function fbm2(x, y, octaves = 4, seed = 1) {
  let v = 0, amp = 0.5, norm = 0;
  for (let i = 0; i < octaves; i++) { v += amp * noise2(x, y, seed + i); norm += amp; x *= 2; y *= 2; amp *= 0.5; }
  return v / norm;
}

/**
 * Time anchors. A film never hard-codes seconds for story beats; it points at the voiceover.
 *   3.2                              absolute seconds
 *   { line: 2 }                      start of narration line 2 (0-based)
 *   { line: 2, edge: 'end', off: 0.3 }
 *   { word: 'dragon', off: -0.1 }    start of the first word containing "dragon"
 * @param {any} a @param {{lines: any[], words: any[], duration: number}} timing
 */
export function resolveTime(a, timing) {
  if (typeof a === 'number') return a;
  if (a === undefined || a === null) throw new Error('Missing time anchor');
  const off = a.off || 0;
  if (a.word !== undefined) {
    const w = timing.words.find((x) => (a.line === undefined || x.line === a.line) && x.w.toLowerCase().includes(String(a.word).toLowerCase()));
    if (!w) throw new Error(`Anchor word "${a.word}" is not in the narration`);
    return (a.edge === 'end' ? w.e : w.s) + off;
  }
  if (a.line !== undefined) {
    const l = timing.lines[a.line];
    if (!l) throw new Error(`Anchor line ${a.line} does not exist (there are ${timing.lines.length} lines)`);
    return (a.edge === 'end' ? l.end : l.start) + off;
  }
  if (a.end !== undefined) return timing.duration + off;
  throw new Error('Bad time anchor ' + JSON.stringify(a));
}
````

**File `src/camera.js`**

<!-- file: src/camera.js part 1/1 -->
````js
// @ts-check
// The director of photography. A shot names a SIZE and a SUBJECT; distance is calculated, never guessed.
import * as THREE from 'three';
import { clamp, lerp, ease, noise1, DEG } from './core.js';

/** h = metres of the world visible from top to bottom of frame at the subject. part = where the lens aims. */
export const SIZES = {
  xwide: { h: 5.2, part: 'body' }, wide: { h: 3.3, part: 'body' }, full: { h: 2.3, part: 'body' },
  cowboy: { h: 1.55, part: 'waist' }, medium: { h: 1.15, part: 'chest' }, closeup: { h: 0.68, part: 'head' }, ecu: { h: 0.3, part: 'eyes' },
};
export const CAMERA_DEFAULT = { size: 'full', on: null, az: 0, el: 0, lens: 45, roll: 0, sx: 0, sy: 0, hand: 0, dof: 0 };

/**
 * @param {any} spec camera block of a shot; `to` holds end values for a move
 * @param {number} t @param {{start:number,end:number}} shot
 * @param {(on:any, part:string)=>THREE.Vector3} point resolves a subject to a world position
 */
export function solveCamera(spec, t, shot, point, aspect) {
  const a = { ...CAMERA_DEFAULT, ...spec }, b = { ...a, ...(spec.to || {}) };
  for (const c of [a, b]) if (!SIZES[c.size]) throw new Error(`Unknown shot size "${c.size}". Valid: ${Object.keys(SIZES).join(', ')}`);
  const span = spec.moveDur ?? shot.end - shot.start, u = ease(spec.ease || 'inout', (t - shot.start - (spec.moveDelay || 0)) / span);
  const n = (k) => lerp(a[k], b[k], u);
  const h = lerp(a.h ?? SIZES[a.size].h, b.h ?? SIZES[b.size].h, u);
  const target = point(a.on, a.part || SIZES[a.size].part).lerp(point(b.on, b.part || SIZES[b.size].part), u);
  const lens = n('lens'), vfov = 2 * Math.atan(35 / (2 * lens)), dist = h / (2 * Math.tan(vfov / 2));
  const az = n('az') * DEG, el = n('el') * DEG;
  const out = new THREE.Vector3(Math.sin(az) * Math.cos(el), Math.sin(el), Math.cos(az) * Math.cos(el));
  const pos = target.clone().addScaledVector(out, dist);
  if (pos.y < 0.12) pos.y = 0.12; // never below the floor
  // frame the subject off-centre (sx, sy in screen halves: +x right, +y up) without turning the lens
  const fwd = target.clone().sub(pos).normalize();
  const right = fwd.clone().cross(new THREE.Vector3(0, 1, 0)).normalize(), up = right.clone().cross(fwd);
  const shift = right.multiplyScalar(-n('sx') * (h / 2) * aspect).addScaledVector(up, -n('sy') * (h / 2));
  pos.add(shift); target.add(shift);
  return { pos, target, fov: vfov / DEG, roll: n('roll'), hand: n('hand'), dof: n('dof'), dist };
}

export function placeCamera(camera, c, t) {
  camera.position.copy(c.pos); camera.fov = c.fov; camera.up.set(0, 1, 0); camera.lookAt(c.target);
  if (c.hand) {
    camera.rotateY((noise1(t * 1.7, 11) - 0.5) * c.hand * 2.4 * DEG);
    camera.rotateX((noise1(t * 2.1, 12) - 0.5) * c.hand * 1.8 * DEG);
  }
  camera.rotateZ(c.roll * DEG + (c.hand ? (noise1(t * 1.3, 13) - 0.5) * c.hand * 1.2 * DEG : 0));
  camera.near = clamp(c.dist * 0.05, 0.02, 0.3); camera.far = 400;
  camera.updateProjectionMatrix(); camera.updateMatrixWorld(true);
}
````

# Chapter 08 - Procedural Modeling Fundamentals

**Chapter card**

```yaml
PURPOSE: "finished-looking forms made by code"
INPUTS: "dimensions in metres and a silhouette you can describe"
DECISION: "profile sweep or loft for organic forms; boxes only for truly boxy things"
ARCHITECTURE: "src/geo.js builders -> body, face and set builders"
IMPLEMENTATION: "src/geo.js"
INTEGRATION: "meshes take materials from env.mat so both modes work"
DIAGNOSTICS: "validateGeometry, then a still from three angles"
```

```yaml
MODULE_04:
  what_you_learn: to build real surfaces from parameters instead of stacking primitives
  why: stacked spheres and boxes read as placeholders
  problem: organic shapes need continuous cross-sections
  decision: loft for bodies, extrude for flat-cut things, lathe for round things, tube for strands
  procedure: [choose representation, list parameters, generate vertices, indices, normals, UVs, check]
  code: src/geo.js
  correct_result: one closed surface with smooth shading and no seams
  incorrect_result: visible joins, inside-out faces, gaps
  detection: geometryProblems(geo, name); wireframe still
  repair: check ring point counts and winding
  completion: [no geometry problems, silhouette reads at thumbnail size]
```

## 08.1 Representation table

| Method | Parameters | Vertices / indices | Normals, UVs | Use | Validate |
|---|---|---|---|---|---|
| parametric | u,v ranges, function | grid; two triangles per cell | computed; uv = (u,v) | terrain, sheets | finite values |
| loft (profile mesh) | rings: centre, rx, rz, rzb, superellipse n | (seg+1) per ring, quads between rings, fan caps | seam normals welded; u around, v along | torso, limbs, nose, palm | winding outward |
| sweep / tube | path points, radius per point | rings along a CatmullRom curve | per ring | hair locks, lips, cords | no self-crossing |
| extrude + bevel | 2D shape, holes, depth | built by three.js | hard edges with bevel | walls, furniture, signs | holes inside outline |
| lathe | 2D profile, segments | profile x segments | smooth | tanks, pots, bottles | profile starts at axis |
| subdivision | cage, passes | x4 per pass | recompute | soft props (T66) | manifold |
| boolean (2D) | outline minus paths | extrude | - | openings (T14) | no overlap |
| SDF / volumetric | distance function | ray-marched in a shader | gradient | light beams, orbs (T40, T62) | step count |
| displacement | height function, strength | existing mesh | recompute | rock (T67) | no tears |
| modular | tested parts + transforms | shared / instanced | shared | streets, shelves | scale 1 = metres |

For every mesh also decide: material, triangle budget (character about 6-9 thousand, set under 60 thousand), and when it is disposed.

## 08.2 The loft, bevel and tube builders

```yaml
CONCEPT:        rings of points joined into a skin
ALGORITHM:      for each ring place seg+1 points on a superellipse; join ring i to i+1; close ends; compute normals; weld the seam; flip if facing inward
DO:             change radius gradually (under 40% between neighbouring rings)
DON'T:          use rings with different point counts; leave open ends visible
ACCEPTANCE:     geometryProblems returns an empty list
```

**File `src/geo.js`**

<!-- file: src/geo.js part 1/1 -->
````js
// @ts-check
// Mesh construction. Everything organic in the kit is a "loft": rings of points joined into a surface.
import * as THREE from 'three';

const V = (a) => new THREE.Vector3(a[0], a[1], a[2]);

/**
 * Loft a closed (or partly open) surface through rings.
 * @param {Array<{c:number[], rx:number, rz:number, rzb?:number, n?:number, w?:number[][]}>} rings
 *   c centre, rx half-width, rz front half-depth, rzb back half-depth, n superellipse exponent
 *   (2 = ellipse, 3 = boxier), w skin weights [[boneIndex, weight], ...] up to 4.
 * @param {{seg?:number, capStart?:boolean, capEnd?:boolean, arc?:number[]}} [o]
 *   arc = [startRad, endRad] for an open surface (jacket front). Angle PI/2 is the front (+Z).
 */
export function loft(rings, o = {}) {
  const seg = o.seg ?? 24, arc = o.arc ?? [0, Math.PI * 2], closed = !o.arc;
  const cols = seg + 1; // the seam column is duplicated so UVs stay continuous
  const pos = [], uv = [], idx = [], skinI = [], skinW = [];
  const skinned = rings.every((r) => r.w);
  const axisX = new THREE.Vector3(1, 0, 0), axisZ = new THREE.Vector3(0, 0, 1), axisY = new THREE.Vector3(0, 1, 0);
  const frames = rings.map((r, j) => {
    const t = V(rings[Math.min(j + 1, rings.length - 1)].c).sub(V(rings[Math.max(j - 1, 0)].c)).normalize();
    const frontRef = Math.abs(t.dot(axisZ)) > 0.8 ? axisY : axisZ; // horizontal paths (shoes) use "up" as front
    const sideRef = Math.abs(t.dot(axisX)) > 0.8 ? axisY : axisX;
    const front = frontRef.clone().addScaledVector(t, -frontRef.dot(t)).normalize();
    const side = sideRef.clone().addScaledVector(t, -sideRef.dot(t)).addScaledVector(front, -sideRef.dot(front)).normalize();
    return { c: V(r.c), side, front };
  });
  const skin = (r) => {
    const w = [...r.w].sort((a, b) => b[1] - a[1]).slice(0, 4);
    const sum = w.reduce((s, x) => s + x[1], 0);
    for (let k = 0; k < 4; k++) { skinI.push(w[k] ? w[k][0] : 0); skinW.push(w[k] ? w[k][1] / sum : 0); }
  };
  rings.forEach((r, j) => {
    const { c, side, front } = frames[j], e = 2 / (r.n ?? 2);
    for (let i = 0; i < cols; i++) {
      const a = arc[0] + ((arc[1] - arc[0]) * i) / seg, cs = Math.cos(a), sn = Math.sin(a);
      const x = Math.sign(cs) * Math.abs(cs) ** e * r.rx;
      const z = Math.sign(sn) * Math.abs(sn) ** e * (sn >= 0 ? r.rz : r.rzb ?? r.rz);
      const p = c.clone().addScaledVector(side, x).addScaledVector(front, z);
      pos.push(p.x, p.y, p.z); uv.push(i / seg, j / (rings.length - 1));
      if (skinned) skin(r);
    }
  });
  for (let j = 0; j < rings.length - 1; j++) for (let i = 0; i < seg; i++) {
    const a = j * cols + i, b = a + cols;
    idx.push(a, b, a + 1, b, b + 1, a + 1);
  }
  // Make every face point outwards, whatever direction the path runs.
  let score = 0;
  const P = (k) => new THREE.Vector3(pos[k * 3], pos[k * 3 + 1], pos[k * 3 + 2]);
  for (let k = 0; k < idx.length; k += 3) {
    const a = P(idx[k]), n = P(idx[k + 1]).sub(a).cross(P(idx[k + 2]).sub(a));
    const ring = Math.min(rings.length - 1, Math.floor(idx[k] / cols));
    score += Math.sign(n.dot(a.clone().sub(frames[ring].c)));
  }
  const flip = score < 0;
  if (flip) for (let k = 0; k < idx.length; k += 3) { const t = idx[k + 1]; idx[k + 1] = idx[k + 2]; idx[k + 2] = t; }
  const cap = (j, isEnd) => {
    const centre = pos.length / 3, c = frames[j].c;
    pos.push(c.x, c.y, c.z); uv.push(0.5, isEnd ? 1 : 0); if (skinned) skin(rings[j]);
    for (let i = 0; i < seg; i++) {
      const a = j * cols + i, b = a + 1;
      const tri = isEnd !== flip ? [centre, a, b] : [centre, b, a];
      idx.push(...tri);
    }
  };
  if (closed && o.capStart !== false) cap(0, false);
  if (closed && o.capEnd !== false) cap(rings.length - 1, true);
  const g = new THREE.BufferGeometry();
  g.setAttribute('position', new THREE.Float32BufferAttribute(pos, 3));
  g.setAttribute('uv', new THREE.Float32BufferAttribute(uv, 2));
  if (skinned) {
    g.setAttribute('skinIndex', new THREE.Uint16BufferAttribute(skinI, 4));
    g.setAttribute('skinWeight', new THREE.Float32BufferAttribute(skinW, 4));
  }
  g.setIndex(idx);
  g.computeVertexNormals();
  if (closed) { // weld the normals across the duplicated seam so no crease shows
    const n = g.attributes.normal;
    for (let j = 0; j < rings.length; j++) {
      const a = j * cols, b = a + seg;
      const v = new THREE.Vector3(n.getX(a) + n.getX(b), n.getY(a) + n.getY(b), n.getZ(a) + n.getZ(b)).normalize();
      n.setXYZ(a, v.x, v.y, v.z); n.setXYZ(b, v.x, v.y, v.z);
    }
  }
  return g;
}

/** Tapered tube through control points (hair strands, collars, brows that never change). */
export function tube(points, radii, seg = 8, steps = 16) {
  const curve = new THREE.CatmullRomCurve3(points.map(V));
  const rings = [];
  for (let i = 0; i <= steps; i++) {
    const u = i / steps, p = curve.getPoint(u), f = u * (radii.length - 1), k = Math.floor(f);
    const r = THREE.MathUtils.lerp(radii[k], radii[Math.min(k + 1, radii.length - 1)], f - k);
    rings.push({ c: [p.x, p.y, p.z], rx: r, rz: r });
  }
  return loft(rings, { seg });
}

/**
 * A tube whose shape changes every frame without allocating new geometry
 * (mouth lines, eyebrows). set() rewrites the vertex positions in place.
 */
export class DynTube {
  constructor(material, steps = 16, seg = 6) {
    this.steps = steps; this.seg = seg;
    const cols = seg + 1, pos = new Float32Array((steps + 1) * cols * 3), idx = [];
    for (let j = 0; j < steps; j++) for (let i = 0; i < seg; i++) {
      const a = j * cols + i, b = a + cols;
      idx.push(a, a + 1, b, b, a + 1, b + 1);
    }
    this.geo = new THREE.BufferGeometry();
    this.geo.setAttribute('position', new THREE.BufferAttribute(pos, 3));
    this.geo.setIndex(idx);
    this.mesh = new THREE.Mesh(this.geo, material);
    this.mesh.frustumCulled = false;
  }
  /** @param {number[][]} points at least 2 @param {number} radius @param {number} [taper] 0..1 thinning at both ends */
  set(points, radius, taper = 0.6) {
    const curve = new THREE.CatmullRomCurve3(points.map(V)), p = this.geo.attributes.position, cols = this.seg + 1;
    const t = new THREE.Vector3(), u = new THREE.Vector3(), w = new THREE.Vector3(), c = new THREE.Vector3();
    for (let j = 0; j <= this.steps; j++) {
      const s = j / this.steps;
      curve.getPoint(s, c); curve.getTangent(s, t);
      u.set(0, 0, 1).addScaledVector(t, -t.z).normalize(); w.crossVectors(t, u);
      const r = radius * (1 - taper * (2 * s - 1) ** 2);
      for (let i = 0; i < cols; i++) {
        const a = (i / this.seg) * Math.PI * 2, x = Math.cos(a) * r, y = Math.sin(a) * r;
        p.setXYZ(j * cols + i, c.x + u.x * x + w.x * y, c.y + u.y * x + w.y * y, c.z + u.z * x + w.z * y);
      }
    }
    p.needsUpdate = true;
    this.geo.computeVertexNormals();
    this.geo.boundingSphere = null;
  }
}

/** A flat band between two point rows, updated in place (mouth interior, teeth). */
export class DynStrip {
  constructor(material, n = 17) {
    this.n = n;
    const idx = [];
    for (let i = 0; i < n - 1; i++) { const a = i * 2; idx.push(a, a + 1, a + 2, a + 2, a + 1, a + 3); }
    this.geo = new THREE.BufferGeometry();
    this.geo.setAttribute('position', new THREE.BufferAttribute(new Float32Array(n * 6), 3));
    this.geo.setIndex(idx);
    this.mesh = new THREE.Mesh(this.geo, material);
    this.mesh.frustumCulled = false;
  }
  set(top, bottom) {
    const p = this.geo.attributes.position;
    for (let i = 0; i < this.n; i++) {
      p.setXYZ(i * 2, top[i][0], top[i][1], top[i][2]);
      p.setXYZ(i * 2 + 1, bottom[i][0], bottom[i][1], bottom[i][2]);
    }
    p.needsUpdate = true;
    this.geo.computeVertexNormals();
  }
}

/** Geometry gate. Returns a list of problems; an empty list means the mesh is sound. */
export function geometryProblems(g, name = 'mesh') {
  const out = [], p = g.attributes.position;
  if (!p || p.count === 0) return [`${name}: no vertices`];
  for (let i = 0; i < p.array.length; i++) if (!Number.isFinite(p.array[i])) { out.push(`${name}: NaN/Infinity position`); break; }
  const n = g.attributes.normal;
  if (n) for (let i = 0; i < n.array.length; i++) if (!Number.isFinite(n.array[i])) { out.push(`${name}: NaN normal`); break; }
  if (g.index) for (let i = 0; i < g.index.count; i++) if (g.index.getX(i) >= p.count) { out.push(`${name}: index out of range`); break; }
  const sw = g.attributes.skinWeight;
  if (sw) for (let i = 0; i < sw.count; i++) {
    const s = sw.getX(i) + sw.getY(i) + sw.getZ(i) + sw.getW(i);
    if (Math.abs(s - 1) > 1e-3) { out.push(`${name}: skin weights do not sum to 1`); break; }
  }
  return out;
}
````

# Chapter 09 - Professional Character and Facial Construction

**Chapter card**

```yaml
CONCEPT: "one connected body with a face built on the head surface"
PURPOSE: "characters that keep identity and never fall apart"
INPUTS: "preset values: height, proportions, colours, hair"
DECISION: "choose a preset and change parameters before writing geometry"
ALGORITHM: "skeleton -> skinned body -> head -> face features -> hair and clothes"
ARCHITECTURE: "body.js builds, face.js animates, perform.js drives"
IMPLEMENTATION: "src/body.js, src/face.js"
INTEGRATION: "film.js names the preset in its cast block"
DIAGNOSTICS: "catalog stills of front, side and every face used"
ACCEPTANCE: "no gaps, floating features or identity change between shots"
```

```yaml
MODULE_05:
  what_you_learn: anatomy that stays connected in every pose
  why: viewers notice broken humans before anything else
  problem: limbs detach at joints and faces float
  decision: skinned lofts for torso; limbs start INSIDE their parent; face parts sit on a sampled skull surface
  procedure: [skeleton, torso rings with weights, pelvis, limbs, hands, shoes, head, hair, face controls]
  code: body.js, face.js
  correct_result: no gap at any joint from any angle
  incorrect_result: visible sockets, sliding eyes, arm ring cutting through chest
  detection: pose catalog from three camera angles
  repair: extend the hidden start of the limb; adjust ring weights
  completion: [catalog of poses and faces inspected]
```

## 09.1 Proportions (metres, standing 1.75)

```yaml
joints: {hips: 0.93, spine: 1.06, chest: 1.22, neck: 1.43, head: 1.52, shoulder: [0.175, 1.37], elbow: [0.213, 1.09], wrist: [0.235, 0.85], hip: [0.09, 0.90], knee: [0.098, 0.49], ankle: [0.102, 0.085]}
limb_lengths: {thigh: 0.41, shin: 0.405, upper_arm: 0.28, fore_arm: 0.24}
style: "slightly large head (scale 1.06) so expressions read on a phone"
```

## 09.2 Anatomy rules

| DO | DON'T |
|---|---|
| start the upper arm ring inside the torso with blended chest/arm weights | place a separate sphere as a shoulder and call it connected |
| give every finger two segments with curls | use mitten blobs or six fingers |
| follow the skull surface (`surfaceZ`) for eyes, brows, mouth | hand-type z values for face parts |
| keep left = +X everywhere | mirror by negative scale on skinned meshes |

Known limit of this kit: shoulder and knee joints show a soft round form in some extreme poses. Avoid extreme close-ups of shoulders.

## 09.3 Face construction

Head: superellipse cross-sections with width, front and back profiles by height, plus relief for sockets, brow, cheeks, chin. Eyes: ball, iris, pupil, glint, rotating lids. Brows: rebuilt tube from height, tilt, arch. Mouth: interior, teeth strip, tongue strip, lip tubes, closed line. Extras: blush, tears, sweat, gloom lines, floating marks.

## 09.4 Facial controls

```yaml
eye: "openness multiplier"    lidT/lidB: "0 open .. 1 closed"    pupil: size    lookX/lookY: -1..1
brY: raise    brT: "tilt (+ angry, - worried)"    brA: arch
open: "mouth 0..1"    mw: width    smile: "-1..1"    skew: one-sided    wave: wobbly
teeth/tongue: visibility    blush/tear/sweat/vein/gloom: 0..1
shape: [open, happy, closed, wink, x, heart, star, spiral]
marks: [exclaim, question, hearts, zzz, dots, anger, sparkle]
```

## 09.5 New character look

Add an entry to `PRESETS` in body.js: skin, hair, hairHi, iris, lip, hairStyle (short, swept, curly, bob), jacket, shirt, pants, shoe, sleeve, open, scale, broad. Then run the pose catalog and check mode.

**File `src/body.js`**

<!-- file: src/body.js part 1/1 -->
````js
// @ts-check
// A rigged human: one skeleton, skinned lofts for torso and limbs, rigid head/hands/feet on their bones.
// Bind pose: standing, arms down, every bone rotation = identity. Character faces +Z; its LEFT is +X.
import * as THREE from 'three';
import { loft, tube } from './geo.js';
import { makeHead } from './face.js';
import { lerp, DEG } from './core.js';

export const PRESETS = {
  leo: { skin: 0xf0c4a0, hair: 0x4a2f20, hairHi: 0x6e4a32, iris: 0x5b3b22, lip: 0xb9705f, hairStyle: 'curly',
    jacket: 0x855436, shirt: 0xe6dac0, pants: 0x4b4440, shoe: 0x3f2d24, sleeve: 'long', open: true, scale: 1, broad: 1.04 },
  mara: { skin: 0xd9a57e, hair: 0x2a2433, hairHi: 0x4a3f58, iris: 0x3a2a1c, lip: 0xa8505a, hairStyle: 'bob',
    jacket: 0xa8432f, shirt: 0xf3ead5, pants: 0x3d4a5c, shoe: 0x2c2620, sleeve: 'long', open: true, scale: 0.95, broad: 0.9 },
  sam: { skin: 0x9a6a48, hair: 0x17110e, hairHi: 0x33241c, iris: 0x2b1a10, lip: 0x7d4438, hairStyle: 'short',
    jacket: 0x3f7a6a, shirt: 0x3f7a6a, pants: 0x2f3440, shoe: 0xd8d2c4, sleeve: 'short', open: false, scale: 1.03, broad: 1.08 },
};

// name, parent, bind position in character space (metres)
export const SKELETON = [
  ['hips', null, [0, 0.93, 0]], ['spine', 'hips', [0, 1.06, 0]], ['chest', 'spine', [0, 1.22, 0]],
  ['neck', 'chest', [0, 1.43, -0.005]], ['head', 'neck', [0, 1.52, 0]],
  ['lArm', 'chest', [0.175, 1.37, 0]], ['lFore', 'lArm', [0.213, 1.09, -0.004]], ['lHand', 'lFore', [0.235, 0.85, 0.006]],
  ['rArm', 'chest', [-0.175, 1.37, 0]], ['rFore', 'rArm', [-0.213, 1.09, -0.004]], ['rHand', 'rFore', [-0.235, 0.85, 0.006]],
  ['lThigh', 'hips', [0.09, 0.90, 0]], ['lShin', 'lThigh', [0.098, 0.49, 0.008]], ['lFoot', 'lShin', [0.102, 0.085, -0.004]],
  ['rThigh', 'hips', [-0.09, 0.90, 0]], ['rShin', 'rThigh', [-0.098, 0.49, 0.008]], ['rFoot', 'rShin', [-0.102, 0.085, -0.004]],
];
const ID = Object.fromEntries(SKELETON.map((b, i) => [b[0], i]));
const W = (...pairs) => pairs.map(([n, w]) => [ID[n], w]);

/** Finger curl (0 straight .. 1 closed) per shape: [index, middle, ring, little, thumb] */
export const HANDS = {
  relax: [0.22, 0.3, 0.36, 0.42, 0.15], open: [0, 0, 0, 0, 0], fist: [1, 1, 1, 1, 0.8], grab: [0.55, 0.6, 0.62, 0.65, 0.4],
  point: [0, 1, 1, 1, 0.7], thumb: [1, 1, 1, 1, 0], peace: [0, 0, 1, 1, 0.8], flat: [0.04, 0.02, 0.02, 0.04, 0.3],
};

function makeHand(side, skin) {
  const root = new THREE.Group(), fingers = [];
  root.add(new THREE.Mesh(loft([
    { c: [0, 0.012, 0], rx: 0.017, rz: 0.027 }, { c: [0, -0.028, 0], rx: 0.019, rz: 0.04, n: 2.8 },
    { c: [0, -0.072, 0], rx: 0.015, rz: 0.041, n: 3 }, { c: [0, -0.082, 0], rx: 0.009, rz: 0.035, n: 3 }], { seg: 16 }), skin));
  const segment = (len, r) => new THREE.Mesh(loft([
    { c: [0, 0.007, 0], rx: r * 0.85, rz: r * 0.85 }, { c: [0, -0.004, 0], rx: r, rz: r },
    { c: [0, -len, 0], rx: r * 0.84, rz: r * 0.84 }, { c: [0, -len - r * 0.65, 0], rx: r * 0.35, rz: r * 0.35 }], { seg: 10 }), skin);
  const digit = (pos, l1, l2, r, rest) => {
    const base = new THREE.Group(); base.position.set(pos[0], pos[1], pos[2]); base.rotation.set(rest[0], rest[1], rest[2]);
    const curl = new THREE.Group(), tip = new THREE.Group(); tip.position.y = -l1;
    curl.add(segment(l1, r), tip); tip.add(segment(l2, r * 0.88)); base.add(curl); root.add(base);
    fingers.push({ curl, tip });
  };
  const z = [0.028, 0.009, -0.01, -0.028], len = [[0.038, 0.03], [0.043, 0.034], [0.04, 0.031], [0.031, 0.026]];
  for (let i = 0; i < 4; i++) digit([0, -0.074, z[i]], len[i][0], len[i][1], 0.0098 - (i === 3 ? 0.0012 : 0), [(1.5 - i) * -3.5 * DEG, 0, 0]);
  digit([-side * 0.006, -0.022, 0.03], 0.033, 0.028, 0.012, [-34 * DEG, 0, -side * 14 * DEG]);
  /** @param {number[]} c five curl values */
  const set = (c) => fingers.forEach((f, i) => {
    const thumb = i === 4;
    f.curl.rotation.z = -side * c[i] * (thumb ? 45 : 82) * DEG;
    f.tip.rotation.z = -side * c[i] * (thumb ? 60 : 95) * DEG;
  });
  return { root, set };
}

function makeShoe(mat, spec) {
  const g = new THREE.Group();
  const upper = mat(spec.shoe, { roughness: 0.55 }), sole = mat(0x1d1713, { roughness: 0.8 });
  const ring = (z, y, rx, ry, rb = ry) => ({ c: [0, y, z], rx, rz: ry, rzb: rb, n: 2.5 });
  g.add(new THREE.Mesh(loft([ring(-0.062, -0.042, 0.02, 0.022), ring(-0.045, -0.036, 0.042, 0.038, 0.032), ring(-0.01, -0.026, 0.05, 0.055, 0.044),
    ring(0.045, -0.045, 0.053, 0.038, 0.026), ring(0.105, -0.054, 0.051, 0.028, 0.018), ring(0.15, -0.06, 0.038, 0.019, 0.012), ring(0.168, -0.064, 0.012, 0.008)], { seg: 20 }), upper));
  g.add(new THREE.Mesh(loft([ring(-0.066, -0.075, 0.022, 0.009), ring(-0.045, -0.073, 0.047, 0.012), ring(0.05, -0.073, 0.057, 0.012),
    ring(0.12, -0.073, 0.052, 0.012), ring(0.173, -0.072, 0.016, 0.008)], { seg: 20 }), sole));
  return g;
}

/**
 * @param {string|object} preset name in PRESETS, or {base:'leo', jacket:0x..., ...}
 * @param {(c:number,o?:object)=>THREE.Material} mat  @param {(c:number)=>THREE.Material} flat
 */
export function makeCharacter(preset, mat, flat, name = 'actor') {
  const spec = typeof preset === 'string' ? PRESETS[preset] : { ...PRESETS[preset['base'] || 'leo'], ...preset };
  if (!spec) throw new Error(`Unknown character preset "${preset}". Valid: ${Object.keys(PRESETS).join(', ')}`);
  const root = new THREE.Group(); root.name = name;
  const bones = {}, list = [];
  for (const [n, parent, p] of SKELETON) {
    const b = new THREE.Bone(); b.name = n; bones[n] = b; list.push(b);
    const pp = parent ? SKELETON[ID[parent]][2] : [0, 0, 0];
    b.position.set(p[0] - pp[0], p[1] - pp[1], p[2] - pp[2]);
    (parent ? bones[parent] : root).add(b);
  }
  root.updateMatrixWorld(true);
  const skeleton = new THREE.Skeleton(list);
  const skinned = (geo, material) => {
    const m = new THREE.SkinnedMesh(geo, material);
    m.frustumCulled = false; m.castShadow = m.receiveShadow = true;
    root.add(m); m.bind(skeleton, new THREE.Matrix4());
    return m;
  };
  const skin = mat(spec.skin, { roughness: 0.65 });
  const cloth = (c) => mat(c, { roughness: 0.85 });
  const jacket = cloth(spec.jacket), shirt = cloth(spec.shirt), pants = cloth(spec.pants);
  const k = spec.broad;

  // ---- torso: one table drives shirt, jacket and collar, so they can never disagree
  // y, half width, front depth, back depth, weights
  const T = [
    [0.955, 0.128, 0.086, 0.09, W(['hips', 1])], [1.0, 0.124, 0.087, 0.086, W(['hips', 0.7], ['spine', 0.3])],
    [1.07, 0.118, 0.087, 0.08, W(['spine', 0.8], ['hips', 0.2])], [1.15, 0.126, 0.092, 0.085, W(['spine', 0.7], ['chest', 0.3])],
    [1.23, 0.146, 0.103, 0.094, W(['chest', 0.85], ['spine', 0.15])], [1.31, 0.162, 0.107, 0.099, W(['chest', 1])],
    [1.375, 0.166, 0.096, 0.094, W(['chest', 1])], [1.42, 0.13, 0.076, 0.08, W(['chest', 1])],
    [1.45, 0.072, 0.056, 0.062, W(['chest', 0.6], ['neck', 0.4])], [1.468, 0.046, 0.046, 0.05, W(['neck', 0.7], ['chest', 0.3])],
  ];
  const torsoRings = (grow, from = 0, to = T.length) => T.slice(from, to).map(([y, x, f, b, w]) => ({ c: [0, y, 0], rx: x * (y > 1.1 ? k : 1) + grow, rz: f + grow, rzb: b + grow, n: 2.35, w }));
  skinned(loft(torsoRings(0), { seg: 32 }), spec.open ? shirt : jacket);
  if (spec.open) {
    const gap = 0.34;
    skinned(loft(torsoRings(0.011, 0, 9), { seg: 32, arc: [Math.PI / 2 + gap, Math.PI * 2.5 - gap] }), mat(spec.jacket, { roughness: 0.85, side: THREE.DoubleSide }));
    for (const s of [-1, 1]) { // lapel edges follow the opening exactly
      const a = Math.PI / 2 - s * gap, e = 2 / 2.35;
      skinned(loft(torsoRings(0.012, 0, 9).map((r, i) => ({ c: [Math.sign(Math.cos(a)) * Math.abs(Math.cos(a)) ** e * r.rx, r.c[1], Math.abs(Math.sin(a)) ** e * r.rz],
        rx: 0.006 + (i > 4 ? 0.006 : 0), rz: 0.006, w: r.w })), { seg: 8 }), jacket);
    }
  }
  // pelvis
  skinned(loft([[0.815, 0.07, 0.06, 0.07], [0.855, 0.128, 0.084, 0.1], [0.915, 0.148, 0.096, 0.11], [0.975, 0.132, 0.092, 0.095], [1.005, 0.129, 0.09, 0.09]]
    .map(([y, x, f, b]) => ({ c: [0, y, 0], rx: x + 0.001, rz: f + 0.002, rzb: b + 0.001, n: 2.35, w: y > 0.99 ? W(['hips', 0.7], ['spine', 0.3]) : W(['hips', 1]) })), { seg: 32 }), pants);
  const ringAt = (y, rx, rz, n = 24) => Array.from({ length: n + 1 }, (_, i) => { const a = (i / n) * Math.PI * 2; return [Math.cos(a) * rx, y, Math.sin(a) * rz]; });
  const belt = new THREE.Mesh(tube(ringAt(0.998, 0.134, 0.094), [0.009, 0.009], 8, 48), mat(0x2b201a, { roughness: 0.6 }));
  belt.position.set(0, -0.93, 0); bones.hips.add(belt);
  const collar = new THREE.Mesh(tube(ringAt(0, 0.055, 0.056), [0.014, 0.014], 8, 40), spec.open ? jacket : mat(spec.jacket, { roughness: 0.7 }));
  collar.position.set(0, 1.462 - 1.22, 0.004); collar.rotation.x = 0.16; bones.chest.add(collar);
  // neck
  skinned(loft([[1.40, 0.052, W(['chest', 0.8], ['neck', 0.2])], [1.45, 0.043, W(['neck', 1])], [1.505, 0.042, W(['neck', 0.6], ['head', 0.4])], [1.57, 0.047, W(['head', 1])]]
    .map(([y, r, w]) => ({ c: [0, y, 0.002], rx: r, rz: r, w })), { seg: 20 }), skin);

  const ball = (bone, r, material, offset = [0, 0, 0]) => {
    const m = new THREE.Mesh(new THREE.SphereGeometry(r, 20, 14), material);
    m.position.set(offset[0], offset[1], offset[2]); m.castShadow = true; bones[bone].add(m);
  };
  for (const [s, S] of [[1, 'l'], [-1, 'r']]) {
    // ---- arm: starts INSIDE the torso, so the shoulder can never show a gap
    const A = [
      [0.095, 1.372, 0.046, W(['chest', 0.8], [S + 'Arm', 0.2])], [0.158, 1.366, 0.049, W(['chest', 0.25], [S + 'Arm', 0.75])],
      [0.185, 1.325, 0.05, W([S + 'Arm', 1])], [0.198, 1.23, 0.043, W([S + 'Arm', 1])], [0.209, 1.135, 0.037, W([S + 'Arm', 0.85], [S + 'Fore', 0.15])],
      [0.213, 1.09, 0.036, W([S + 'Arm', 0.5], [S + 'Fore', 0.5])], [0.217, 1.045, 0.037, W([S + 'Fore', 0.85], [S + 'Arm', 0.15])],
      [0.223, 0.98, 0.037, W([S + 'Fore', 1])], [0.232, 0.895, 0.029, W([S + 'Fore', 1])], [0.235, 0.852, 0.027, W([S + 'Fore', 0.8], [S + 'Hand', 0.2])],
    ];
    const rings = (list, grow) => list.map(([x, y, r, w]) => ({ c: [s * x * (y > 1.3 ? k : 1), y, 0], rx: r + grow, rz: r + grow, w }));
    const sleeveMat = spec.open ? jacket : mat(spec.jacket, { roughness: 0.85 });
    if (spec.sleeve === 'long') {
      skinned(loft(rings(A.slice(0, 9), 0.008), { seg: 20 }), sleeveMat);
      skinned(loft(rings(A.slice(7), 0), { seg: 16 }), skin);
      const cuff = new THREE.Mesh(tube(ringAt(0, 0.036, 0.036, 16), [0.007, 0.007], 8, 32), sleeveMat);
      cuff.position.set(s * 0.019, -0.19, 0.006); bones[S + 'Fore'].add(cuff);
    } else {
      skinned(loft(rings(A.slice(0, 4), 0.008), { seg: 20, capEnd: false }), sleeveMat);
      skinned(loft(rings(A.slice(2), 0), { seg: 16 }), skin);
    }
    ball(S + 'Arm', 0.047, sleeveMat);
    const hand = makeHand(s, skin); bones[S + 'Hand'].add(hand.root); bones[S + 'Hand'].userData.hand = hand;
    // ---- leg: starts inside the pelvis
    const L = [
      [0.08, 0.955, 0.07, 0.07, W(['hips', 1])], [0.09, 0.89, 0.078, 0.084, W(['hips', 0.45], [S + 'Thigh', 0.55])],
      [0.093, 0.82, 0.07, 0.073, W([S + 'Thigh', 1])], [0.096, 0.68, 0.06, 0.06, W([S + 'Thigh', 1])], [0.098, 0.55, 0.049, 0.048, W([S + 'Thigh', 0.9], [S + 'Shin', 0.1])],
      [0.098, 0.49, 0.048, 0.046, W([S + 'Thigh', 0.5], [S + 'Shin', 0.5])], [0.099, 0.44, 0.047, 0.047, W([S + 'Shin', 0.9], [S + 'Thigh', 0.1])],
      [0.10, 0.34, 0.047, 0.058, W([S + 'Shin', 1])], [0.102, 0.18, 0.037, 0.04, W([S + 'Shin', 1])], [0.102, 0.075, 0.035, 0.038, W([S + 'Shin', 0.75], [S + 'Foot', 0.25])],
    ];
    skinned(loft(L.map(([x, y, f, b, w]) => ({ c: [s * x, y, 0], rx: f, rz: f, rzb: b, w })), { seg: 22 }), pants);
    ball(S + 'Shin', 0.047, pants);
    const shoe = makeShoe(mat, spec); bones[S + 'Foot'].add(shoe);
  }
  const head = makeHead(spec, mat, flat);
  head.group.position.set(0, 0.146, 0.006); head.group.scale.setScalar(1.06); bones.head.add(head.group);
  root.traverse((o) => { if (o['isMesh'] && !o['material'].transparent) { o.castShadow = true; o.receiveShadow = true; } });
  root.scale.setScalar(spec.scale);
  return { name, root, bones, head, spec, scale: spec.scale };
}
````

**File `src/face.js`**

<!-- file: src/face.js part 1/1 -->
````js
// @ts-check
// Head, face and hair. Head-local space: origin = centre of the skull, +Z = out of the face, metres.
import * as THREE from 'three';
import { loft, tube, DynTube, DynStrip } from './geo.js';
import { clamp, lerp, rng, DEG } from './core.js';

export const HEAD_H = 0.15; // half height
const N = 2.4; // superellipse exponent of the skull cross-section
// Art direction lives in these three profiles: [v, value] with v = y / HEAD_H.
const WIDTH = [[-1, 0.028], [-0.86, 0.058], [-0.62, 0.090], [-0.32, 0.110], [0, 0.118], [0.32, 0.120], [0.62, 0.108], [0.86, 0.074], [1, 0.004]];
const FRONT = [[-1, 0.072], [-0.86, 0.100], [-0.62, 0.106], [-0.32, 0.108], [0, 0.108], [0.32, 0.116], [0.62, 0.106], [0.86, 0.074], [1, 0.004]];
const BACK = [[-1, 0.004], [-0.86, 0.030], [-0.62, 0.072], [-0.32, 0.112], [0, 0.130], [0.32, 0.136], [0.62, 0.124], [0.86, 0.086], [1, 0.004]];

function profile(table, v) {
  const x = clamp(v, -1, 1);
  let i = 0; while (i < table.length - 2 && x > table[i + 1][0]) i++;
  const [a, b] = [table[i], table[i + 1]], u = (x - a[0]) / (b[0] - a[0]);
  const p0 = table[Math.max(0, i - 1)][1], p3 = table[Math.min(table.length - 1, i + 2)][1];
  const u2 = u * u, u3 = u2 * u; // Catmull-Rom
  return 0.5 * (2 * a[1] + (b[1] - p0) * u + (2 * p0 - 5 * a[1] + 4 * b[1] - p3) * u2 + (-p0 + 3 * a[1] - 3 * b[1] + p3) * u3);
}
const gauss = (x, y, cx, cy, sx, sy) => Math.exp(-(((x - cx) / sx) ** 2) - ((y - cy) / sy) ** 2);
/** Sockets, brow ridge, cheeks, chin: added to the front surface only. */
function relief(x, y) {
  const ax = Math.abs(x);
  return -0.011 * gauss(ax, y, 0.043, 0.004, 0.022, 0.018) + 0.0045 * gauss(ax, y, 0.04, 0.033, 0.03, 0.01)
    + 0.004 * gauss(ax, y, 0.062, -0.035, 0.028, 0.026) + 0.007 * gauss(x, y, 0, -0.122, 0.024, 0.018)
    + 0.0035 * gauss(x, y, 0, -0.068, 0.034, 0.022);
}
const sstep = (a, b, x) => { const u = clamp((x - a) / (b - a)); return u * u * (3 - 2 * u); };

/** Front face depth at (x, y). Every facial feature is placed with this, so nothing can float or sink. */
export function surfaceZ(x, y) {
  const v = y / HEAD_H, W = profile(WIDTH, v), q = clamp(1 - Math.abs(x / W) ** N, 0, 1) ** (1 / N);
  return profile(FRONT, v) * q + relief(x, y) * sstep(0, 0.6, q);
}

function skullPoint(v, a, grow = 0) {
  const y = v * HEAD_H, cs = Math.cos(a), sn = Math.sin(a), e = 2 / N;
  const x = Math.sign(cs) * Math.abs(cs) ** e * (profile(WIDTH, v) + grow);
  const q = Math.abs(sn) ** e;
  const z = sn >= 0 ? (profile(FRONT, v) + grow) * q + relief(x, y) * sstep(0, 0.6, q) : -(profile(BACK, v) + grow) * q;
  return [x, y, z];
}
/** A surface over the skull between two height functions of the angle. Used for the head and hair caps. */
function skullShell(vLo, vHi, grow, rows = 40, seg = 56) {
  const pos = [], idx = [], cols = seg + 1;
  for (let j = 0; j <= rows; j++) for (let i = 0; i <= seg; i++) {
    const a = (i / seg) * Math.PI * 2, lo = vLo(a), hi = vHi(a);
    pos.push(...skullPoint(lerp(lo, hi, j / rows), a, typeof grow === 'function' ? grow(j / rows, a) : grow));
  }
  for (let j = 0; j < rows; j++) for (let i = 0; i < seg; i++) {
    const p = j * cols + i, q = p + cols;
    idx.push(p, q, p + 1, q, q + 1, p + 1);
  }
  const g = new THREE.BufferGeometry();
  g.setAttribute('position', new THREE.Float32BufferAttribute(pos, 3));
  g.setIndex(idx); g.computeVertexNormals();
  const n = g.attributes.normal;
  for (let j = 0; j <= rows; j++) { const p = j * cols, q = p + seg;
    const v = new THREE.Vector3(n.getX(p) + n.getX(q), n.getY(p) + n.getY(q), n.getZ(p) + n.getZ(q)).normalize();
    n.setXYZ(p, v.x, v.y, v.z); n.setXYZ(q, v.x, v.y, v.z); }
  return g;
}

/** Hairline height (v) by angle: high on the forehead, lower at temples, lowest at the nape. */
function hairline(style) {
  return (a) => {
    const s = Math.sin(a); // +1 front, -1 back
    const front = sstep(0.55, 1, s), back = sstep(0.0, -0.8, s);
    if (style === 'bob') return lerp(lerp(-0.72, 0.6, sstep(0.45, 0.92, s)), -0.66, back);
    return lerp(lerp(0.12, 0.62, front), -0.52, back);
  };
}

/** @param {string} style 'short'|'swept'|'curly'|'bob' */
function makeHair(style, mat, hiMat) {
  const g = new THREE.Group(), R = rng(style.length * 977 + 13);
  const base = hairline(style), thick = style === 'short' ? 0.006 : 0.012;
  g.add(new THREE.Mesh(skullShell(base, () => 1, (u) => thick * sstep(0, 0.18, u) + 0.0015, 24), mat));
  const strand = (a, v0, v1, lift, r, sweep, m) => {
    const pts = [];
    for (let k = 0; k <= 4; k++) {
      const u = k / 4, v = lerp(v0, v1, u), aa = a + sweep * u * u;
      pts.push(skullPoint(v, aa, thick + lift * Math.sin(Math.PI * Math.min(1, u * 0.9 + 0.05))));
    }
    const mesh = new THREE.Mesh(tube(pts, [r * 0.7, r, r * 0.8, r * 0.15], 6, 10), m);
    g.add(mesh);
  };
  if (style === 'curly') {
    g.add(new THREE.Mesh(skullShell((a) => base(a) + 0.03, () => 1, (u) => 0.02 * sstep(0, 0.35, u) + thick, 24), mat));
    for (let i = 0; i < 74; i++) { // golden-angle spread: even cover, no clumps, no bald patches
      const a = i * 2.39996, lo = base(a) + 0.09, v = lerp(lo, 0.985, (i + 0.5) / 74), p = skullPoint(v, a, thick + 0.022);
      const curl = [], turn = R() * 6.28, r = 0.0105 + R() * 0.004;
      for (let k = 0; k <= 7; k++) { const t = turn + (k / 7) * Math.PI * 1.7, q = r * (1 - k / 11);
        curl.push([p[0] + Math.cos(t) * q, p[1] + Math.sin(t) * q * 0.8, p[2] + Math.sin(t) * q]); }
      g.add(new THREE.Mesh(tube(curl, [0.0085, 0.008, 0.0025], 7, 14), i % 5 === 0 ? hiMat : mat));
    }
  }
  if (style === 'swept' || style === 'short') for (let i = 0; i < 16; i++) {
    const u = i / 15, a = Math.PI * (0.18 + 0.64 * u);
    const L = style === 'short' ? 0.008 : 0.022;
    strand(a, base(a) + 0.02, 0.96, L * (0.7 + R() * 0.6), style === 'short' ? 0.012 : 0.017, -0.9, i % 4 === 0 ? hiMat : mat);
  }
  if (style === 'bob') {
    for (let i = 0; i < 26; i++) { const a = Math.PI * 0.82 + (i / 25) * Math.PI * 1.36; strand(a, 0.95, base(a) - 0.05, 0.012, 0.016, (R() - 0.5) * 0.2, i % 5 === 0 ? hiMat : mat); }
    for (let i = 0; i < 9; i++) { const a = Math.PI * (0.22 + 0.56 * (i / 8)); strand(a, 0.97, 0.47 + R() * 0.05, 0.016, 0.017, 0.35, mat); }
  }
  return g;
}

/** Default face parameters. Every expression is a partial override of these. */
export const FACE_NEUTRAL = {
  eye: 1, pupil: 1, lidT: 0.16, lidB: 0.05, lookX: 0, lookY: 0,
  brY: 0, brT: 0, brA: 0, open: 0, mw: 0.8, smile: 0.12, skew: 0, wave: 0, teeth: 0, tongue: 0,
  blush: 0, tear: 0, sweat: 0, vein: 0, gloom: 0,
  /** @type {string} */ shape: 'open', // open | happy | closed | wink | x | heart | star | spiral
  /** @type {string[]} */ marks: [],   // exclaim | question | hearts | zzz | dots | anger | sparkle
};

function markMesh(kind, mats) {
  const g = new THREE.Group();
  const add = (geo, m, x = 0, y = 0) => { const o = new THREE.Mesh(geo, m); o.position.set(x, y, 0); g.add(o); return o; };
  const shape = (pts) => new THREE.ShapeGeometry(new THREE.Shape(pts.map((p) => new THREE.Vector2(p[0], p[1]))));
  if (kind === 'exclaim') { add(tube([[0, 0.02, 0], [0.004, 0.075, 0]], [0.006, 0.013], 8, 6), mats.mark); add(new THREE.SphereGeometry(0.01, 10, 8), mats.mark, 0, -0.002); }
  if (kind === 'question') { add(tube([[-0.022, 0.055, 0], [0, 0.08, 0], [0.024, 0.056, 0], [0.002, 0.036, 0], [0, 0.02, 0]], [0.009, 0.009], 8, 24), mats.mark); add(new THREE.SphereGeometry(0.01, 10, 8), mats.mark, 0, -0.002); }
  if (kind === 'hearts') for (let i = 0; i < 3; i++) add(heartGeo(0.022 - i * 0.004), mats.heart, (i - 1) * 0.05, (i % 2) * 0.04);
  if (kind === 'zzz') for (let i = 0; i < 3; i++) { const s = 0.016 + i * 0.008; add(tube([[-s, s, 0], [s, s, 0], [-s, -s, 0], [s, -s, 0]], [0.004, 0.004], 6, 36), mats.cool, i * 0.035, i * 0.05); }
  if (kind === 'dots') for (let i = 0; i < 3; i++) add(new THREE.SphereGeometry(0.009, 10, 8), mats.dark, (i - 1) * 0.032, 0);
  if (kind === 'anger') for (let i = 0; i < 4; i++) { const a = i * Math.PI / 2 + 0.78, c = Math.cos(a), s = Math.sin(a);
    add(tube([[c * 0.012, s * 0.03, 0], [c * 0.014, s * 0.014, 0], [c * 0.03, s * 0.012, 0]], [0.005, 0.005], 6, 10), mats.heart); }
  if (kind === 'sparkle') for (let i = 0; i < 3; i++) { const s = 0.028 - i * 0.006;
    add(shape([[0, s], [s * 0.22, s * 0.22], [s, 0], [s * 0.22, -s * 0.22], [0, -s], [-s * 0.22, -s * 0.22], [-s, 0], [-s * 0.22, s * 0.22]]), mats.gold, (i - 1) * 0.06, (i % 2) * 0.05); }
  return g;
}
function starGeo(s) {
  const p = new THREE.Shape();
  for (let i = 0; i <= 10; i++) { const a = Math.PI / 2 + (i * Math.PI) / 5, r = i % 2 ? s * 0.45 : s; p[i ? 'lineTo' : 'moveTo'](Math.cos(a) * r, Math.sin(a) * r); }
  return new THREE.ShapeGeometry(p);
}

function heartGeo(s) {
  const h = new THREE.Shape();
  h.moveTo(0, -s);
  h.bezierCurveTo(-s * 1.6, 0, -s * 0.9, s * 1.3, 0, s * 0.45);
  h.bezierCurveTo(s * 0.9, s * 1.3, s * 1.6, 0, 0, -s);
  return new THREE.ShapeGeometry(h);
}

/**
 * Build a head. Returns { group, apply(params, t) }.
 * @param {{skin:number, hair:number, hairHi:number, iris:number, lip:number, hairStyle:string}} spec
 * @param {(color:number, o?:object)=>THREE.Material} mat material factory from look.js
 * @param {(color:number)=>THREE.Material} flat unlit material factory
 */
export function makeHead(spec, mat, flat) {
  const group = new THREE.Group();
  const skin = mat(spec.skin, { roughness: 0.65 });
  const lipM = mat(spec.lip, { roughness: 0.5 });
  const hairM = mat(spec.hair, { roughness: 0.55, side: THREE.DoubleSide }), hairHi = mat(spec.hairHi, { roughness: 0.5 });
  const dark = flat(0x2a1a17), white = mat(0xf4f1ea, { roughness: 0.25 });
  const iris = mat(spec.iris, { roughness: 0.2 }), pupilM = flat(0x140d0c), glint = flat(0xffffff);
  const inside = flat(0x4a1518), tongueM = flat(0xc4636a), teethM = flat(0xf3eee2);
  const skull = new THREE.Mesh(skullShell(() => -1, () => 1, 0), skin);
  skull.material.side = THREE.FrontSide; group.add(skull);
  const chinCap = new THREE.Mesh(new THREE.CircleGeometry(0.03, 20), skin);
  chinCap.rotation.x = Math.PI / 2; chinCap.position.set(0, -HEAD_H + 0.001, 0.03); group.add(chinCap);
  group.add(makeHair(spec.hairStyle, hairM, hairHi));

  // Nose: a small lofted wedge, its base sunk into the face so there is no visible seam.
  const nz = (y, out) => surfaceZ(0, y) + out;
  group.add(new THREE.Mesh(loft([
    { c: [0, 0.01, nz(0.01, -0.008)], rx: 0.006, rz: 0.006 }, { c: [0, -0.012, nz(-0.012, 0)], rx: 0.009, rz: 0.008 },
    { c: [0, -0.032, nz(-0.032, 0.007)], rx: 0.0135, rz: 0.012 }, { c: [0, -0.041, nz(-0.041, -0.004)], rx: 0.009, rz: 0.007 },
  ], { seg: 16 }), skin));
  for (const s of [-1, 1]) { // ears
    const ear = new THREE.Mesh(new THREE.TorusGeometry(0.021, 0.0095, 10, 20), skin);
    ear.position.set(s * 0.117, -0.012, -0.012); ear.rotation.y = s * 1.25; ear.scale.set(0.8, 1.2, 1); group.add(ear);
  }

  const R = 0.0245, eyes = [];
  for (const s of [1, -1]) { // s = +1 is the character's LEFT eye
    const ex = s * 0.043, ey = 0.004, root = new THREE.Group();
    root.position.set(ex, ey, surfaceZ(ex, ey) - 0.0165); group.add(root);
    const ball = new THREE.Group(); root.add(ball);
    ball.add(new THREE.Mesh(new THREE.SphereGeometry(R, 28, 20), white));
    const gaze = new THREE.Group(); ball.add(gaze);
    const capGeo = (r, ang) => { const g = new THREE.SphereGeometry(r, 24, 8, 0, Math.PI * 2, 0, ang); g.rotateX(Math.PI / 2); return g; };
    const irisM = new THREE.Mesh(capGeo(R * 1.006, 0.52), iris), pup = new THREE.Mesh(capGeo(R * 1.012, 0.27), pupilM);
    const spark = new THREE.Mesh(new THREE.SphereGeometry(R * 0.11, 8, 6), glint);
    spark.position.set(0.007, 0.008, R * 1.0); gaze.add(irisM, pup, spark);
    const lid = (upper) => new THREE.Mesh(new THREE.SphereGeometry(R * 1.09, 28, 14, 0, Math.PI * 2, upper ? 0 : Math.PI / 2, Math.PI / 2), skin);
    const up = lid(true), lo = lid(false); ball.add(up, lo);
    const lash = new THREE.Mesh(new THREE.TorusGeometry(R * 1.1, 0.0017, 5, 24, Math.PI), dark);
    lash.rotation.x = Math.PI / 2; up.add(lash); // the dark rim of the upper lid
    const line = new DynTube(dark, 24, 5); group.add(line.mesh);
    const heart = new THREE.Mesh(heartGeo(0.018), flat(0xe0364a)), star = new THREE.Mesh(starGeo(0.022), flat(0xf4c531));
    for (const o of [heart, star]) { o.position.set(ex, ey, surfaceZ(ex, ey) + 0.016); o.visible = false; group.add(o); }
    const tearM = mat(0x9fd8ff, { roughness: 0.1, transparent: true, opacity: 0.85 });
    const tear = new THREE.Mesh(new THREE.SphereGeometry(0.008, 12, 10), tearM); tear.scale.set(0.8, 1.4, 0.5); group.add(tear);
    eyes.push({ s, ex, ey, ball, gaze, pup, up, lo, line, heart, star, tear });
  }

  const brows = [1, -1].map((s) => { const b = new DynTube(mat(spec.hair, { roughness: 0.6 }), 12, 6); group.add(b.mesh); return { s, b }; });
  const M = 17, interior = new DynStrip(inside, M), teeth = new DynStrip(teethM, M), tongue = new DynStrip(tongueM, M);
  const lipU = new DynTube(lipM, 24, 6), lipL = new DynTube(lipM, 24, 6), mline = new DynTube(dark, 24, 5);
  group.add(interior.mesh, teeth.mesh, tongue.mesh, lipU.mesh, lipL.mesh, mline.mesh);

  const blushM = new THREE.MeshBasicMaterial({ color: 0xe8556a, transparent: true, opacity: 0, depthWrite: false });
  const blush = [1, -1].map((s) => { const x = s * 0.063, y = -0.033, m = new THREE.Mesh(new THREE.CircleGeometry(0.02, 20), blushM);
    m.position.set(x, y, surfaceZ(x, y) + 0.0035); m.rotation.y = s * 0.5; m.scale.y = 0.6; group.add(m); return m; });
  const sweat = new THREE.Mesh(new THREE.SphereGeometry(0.011, 12, 10), mat(0xbfe6ff, { roughness: 0.1 })); sweat.scale.set(0.75, 1.3, 0.6); group.add(sweat);
  const gloomM = new THREE.MeshBasicMaterial({ color: 0x38406e, transparent: true, opacity: 0, depthWrite: false });
  const gloom = new THREE.Group(); group.add(gloom);
  for (let i = -3; i <= 3; i++) { const x = i * 0.018, pts = [0.085, 0.07, 0.055 - (3 - Math.abs(i)) * 0.004].map((y) => [x, y, surfaceZ(x, y) + 0.014]); gloom.add(new THREE.Mesh(tube(pts, [0.0035, 0.0025, 0.0008], 5, 8), gloomM)); }
  const markMats = { mark: flat(0xffd23f), heart: flat(0xe0364a), cool: flat(0x8fc4ff), dark: flat(0x2a1a17), gold: flat(0xffe27a) };
  const marks = {};
  for (const k of ['exclaim', 'question', 'hearts', 'zzz', 'dots', 'anger', 'sparkle']) {
    marks[k] = markMesh(k, markMats); marks[k].position.set(k === 'anger' ? 0.085 : 0.1, k === 'anger' ? 0.1 : 0.175, k === 'anger' ? 0.1 : 0.05); marks[k].visible = false; group.add(marks[k]);
  }

  const onFace = (x, y, lift) => [x, y, surfaceZ(x, y) + lift];

  /** @param {typeof FACE_NEUTRAL} p  @param {number} t film time  @param {number} blink 0..1 */
  function apply(p, t, blink = 0) {
    // ---- eyes
    for (const e of eyes) {
      const shape = p.shape === 'wink' ? (e.s > 0 ? 'happy' : 'open') : p.shape;
      const ballOn = shape === 'open';
      e.ball.visible = ballOn; e.line.mesh.visible = !ballOn && shape !== 'heart' && shape !== 'star';
      e.heart.visible = shape === 'heart'; e.star.visible = shape === 'star';
      const beat = 1 + 0.1 * Math.sin(t * 9);
      e.heart.scale.setScalar(beat); e.star.scale.setScalar(beat); e.star.rotation.z = t * 1.5;
      const open = clamp(p.eye, 0.3, 1.6);
      e.ball.scale.set(lerp(1, open, 0.35), lerp(1, open, 0.55), 1);
      const lidT = clamp(lerp(p.lidT - (open - 1) * 0.5, 1.0, blink)), lidB = clamp(lerp(p.lidB, 0.25, blink));
      e.up.rotation.x = lerp(-66, 14, lidT) * DEG; e.lo.rotation.x = lerp(58, -8, lidB) * DEG;
      e.up.rotation.z = -e.s * clamp(p.brT, -1, 1) * 9 * DEG;
      e.gaze.rotation.set(-p.lookY * 0.42, p.lookX * 0.5, 0);
      e.pup.scale.set(clamp(p.pupil, 0.3, 1.8), clamp(p.pupil, 0.3, 1.8), 1);
      if (e.line.mesh.visible) {
        const pts = [], z = 0.012;
        if (shape === 'spiral') for (let i = 0; i <= 24; i++) { const a = i * 0.62 + t * 4 * e.s, r = 0.002 + i * 0.00075; pts.push(onFace(e.ex + Math.cos(a) * r, e.ey + Math.sin(a) * r, z)); }
        else if (shape === 'x') { const d = 0.014; pts.push(onFace(e.ex - d, e.ey + d, z), onFace(e.ex, e.ey, z + 0.002), onFace(e.ex + d, e.ey - d, z), onFace(e.ex, e.ey, z + 0.002), onFace(e.ex + d, e.ey + d, z), onFace(e.ex, e.ey, z + 0.002), onFace(e.ex - d, e.ey - d, z)); }
        else for (let i = 0; i <= 6; i++) { const u = i / 3 - 1; pts.push(onFace(e.ex + u * 0.019, e.ey + (shape === 'happy' ? 0.011 : -0.004) * (1 - u * u) - 0.002, z)); }
        e.line.set(pts, shape === 'spiral' ? 0.0022 : 0.0036, shape === 'x' || shape === 'spiral' ? 0 : 0.6);
      }
      const drip = (t * 0.55 + (e.s > 0 ? 0 : 0.5)) % 1;
      e.tear.visible = p.tear > 0.03;
      e.tear.position.set(...onFace(e.ex + e.s * 0.012, e.ey - 0.022 - drip * 0.07 * p.tear, 0.01));
      e.tear.scale.set(0.8 * p.tear, 1.4 * p.tear, 0.5 * p.tear);
    }
    // ---- brows
    for (const { s, b } of brows) {
      const asym = s > 0 ? p.brA : -p.brA;
      const y = 0.042 + p.brY * 0.016 + asym * 0.011;
      const at = (x, yy) => onFace(s * x, yy, 0.0085);
      b.set([at(0.016, y - p.brT * 0.016), at(0.043, y + 0.006), at(0.068, y + p.brT * 0.006 - 0.004)], 0.0058, 0.55);
    }
    // ---- mouth: two curves; everything else is stretched between them
    const hw = 0.041 * clamp(p.mw, 0.25, 1.5), cy = -0.072, open = clamp(p.open, 0, 1.3);
    const up = [], lo = [], upT = [], loT = [], teethB = [], tongueT = [];
    for (let i = 0; i < M; i++) {
      const s = i / (M - 1) * 2 - 1, x = s * hw, round = Math.sqrt(Math.max(0, 1 - s * s));
      const curve = cy + p.smile * 0.02 * (s * s - 0.4) + p.skew * s * 0.009 + p.wave * Math.sin(s * Math.PI * 3) * 0.0045;
      const yu = curve + open * 0.012 * round, yl = curve - open * 0.042 * round;
      up.push(onFace(x, yu, 0.006)); lo.push(onFace(x, yl, 0.006));
      upT.push(onFace(x, yu, 0.0042)); loT.push(onFace(x, yl, 0.0042));
      teethB.push(onFace(x, Math.max(yl, yu - 0.013 * p.teeth * (round > 0.3 ? 1 : 0)), 0.0052));
      tongueT.push(onFace(x, Math.min(yu, yl + 0.016 * p.tongue * round * open), 0.0056));
    }
    const isOpen = open > 0.04;
    interior.mesh.visible = isOpen; teeth.mesh.visible = isOpen && p.teeth > 0.03; tongue.mesh.visible = isOpen && p.tongue > 0.03;
    lipU.mesh.visible = lipL.mesh.visible = isOpen; mline.mesh.visible = !isOpen;
    if (isOpen) {
      interior.set(upT, loT); teeth.set(upT.map((q) => [q[0], q[1], q[2] + 0.0009]), teethB); tongue.set(tongueT, loT.map((q) => [q[0], q[1], q[2] + 0.0012]));
      lipU.set(up, 0.0033, 0.45); lipL.set(lo, 0.0042, 0.55);
    } else mline.set(up, 0.0033, 0.55);
    // ---- extras
    blushM.opacity = clamp(p.blush) * 0.55; for (const m of blush) m.visible = p.blush > 0.02;
    sweat.visible = p.sweat > 0.03;
    const sd = (t * 0.7) % 1;
    sweat.position.set(0.082, 0.062 - sd * 0.035, surfaceZ(0.082, 0.062) + 0.012); sweat.scale.set(0.75 * p.sweat, 1.3 * p.sweat, 0.6 * p.sweat);
    gloomM.opacity = clamp(p.gloom) * 0.7; gloom.visible = p.gloom > 0.02;
    for (const k of Object.keys(marks)) {
      const m = marks[k]; m.visible = p.marks.includes(k) || (k === 'anger' && p.vein > 0.3);
      if (m.visible) { m.scale.setScalar(1 + 0.08 * Math.sin(t * 7)); m.position.y = (k === 'anger' ? 0.1 : 0.175) + 0.008 * Math.sin(t * 3.1); }
    }
  }
  return { group, apply };
}
````

## 09.6 Expression catalogue (the emotions from the reference sheets)

All of these exist as `face:` names: normal, happy, laugh, excited, confident, smug, cool, proud, relieved, romantic, starstruck, flirty, determined, serious, angry, pissed, rage, annoyed, irritated, frustrated, disgusted, fear, scared, horror, shock, surprised, incredulous, confused, huh, thinking, hopeful, shy, embarrassed, awkward, flustered, nervous, sad, crying, hurt, bereft, bored, sleepy, asleep, tired, ill, dazed, deadInside, knockedOut, sarcastic, silly, meme, crazy, creepy, evil, desperate, broken, distorted, triumph, hollow

To make a new one, add to `FACES` in library.js, changing only the controls that differ from neutral, then run `node tools/capture.mjs catalog faces review/faces.jpg yourName` and LOOK.

| Emotion | Eyes | Brows | Mouth | Extra |
|---|---|---|---|---|
| joy | happy shape | raised | open wide, teeth | blush |
| anger | narrow lids | strong + tilt | tight or shouting | anger mark |
| fear | wide, small pupil | raised, - tilt | wavy open | sweat |
| sadness | half lids, look down | - tilt | downturned | tear |
| surprise | wide | high | round open | exclaim |
| sarcasm | half lids | uneven | skewed smile | - |

# Chapter 10 - Clothing, Hair, Props, Accessory Modeling

**Chapter card**

```yaml
IMPLEMENTATION: "src/body.js (clothes, hair) and src/sets.js (props)"
INTEGRATION: "attach to a bone so the item follows the motion"
```

```yaml
CONCEPT:        clothing is a second shell around the same rings as the body
PURPOSE:        no clipping and no floating cloth
INPUTS:         torso ring table, preset colours
DECISION:       tight clothes = colour on the body loft; jacket = slightly larger open shell with the same weights
ALGORITHM:      offset the body rings by 6-12 mm; leave an arc gap for an open front; add lapels, collar, belt, cuffs
ARCHITECTURE:   body.js builds all clothing from one table
DO:             give cloth the SAME skin weights as the body under it
DON'T:          attach a rigid jacket mesh to one bone
DIAGNOSTICS:    torso twist and shrug poses; look for body colour poking through
ACCEPTANCE:     no poke-through in the pose catalog
```

## 10.1 Hair

```yaml
CONCEPT:  "a smooth cap that follows the skull, then locks lying on it"
curly:    "74 curls spread by golden angle, each a tapered tube curl"
failure:  [bald patches -> more locks, spiky noise -> fatter tapered locks, hair in eyes -> raise hairline]
never:    thousands of thin strands (slow and shimmering)
```

## 10.2 Props

```yaml
procedure: [real dimensions in metres, choose method from 08.1, 2-4 material colours, bevel hard edges, origin at the base, cast shadow]
holding:   "parent the prop to bones.rHand and use hand: 'grab'; check from two angles"
quality:   "a prominent prop needs silhouette + secondary detail + material break; a bare box is not a finished asset"
```
Example (a mug): lathe profile for the body, torus arc for the handle, darker disc for the drink, height 0.1 m, origin at the bottom.

```js
export function makeMug(mat) {
  const profile = [[0, 0], [0.038, 0], [0.042, 0.01], [0.042, 0.1], [0.038, 0.1], [0.038, 0.012], [0, 0.012]].map(([x, y]) => new THREE.Vector2(x, y));
  const g = new THREE.Group();
  g.add(new THREE.Mesh(new THREE.LatheGeometry(profile, 32), mat.mat(0xd9d2c5)));
  const handle = new THREE.Mesh(new THREE.TorusGeometry(0.028, 0.007, 10, 24, Math.PI), mat.mat(0xd9d2c5));
  handle.rotation.z = -Math.PI / 2; handle.position.set(0.042, 0.052, 0); g.add(handle);
  const drink = new THREE.Mesh(new THREE.CircleGeometry(0.037, 32), mat.mat(0x4a2c1a));
  drink.rotation.x = -Math.PI / 2; drink.position.y = 0.088; g.add(drink);
  return g;
}
```
Status: this snippet follows the kit's APIs but was not rendered. Render it before use.

# Chapter 11 - Environment, Architecture, Terrain Modeling

**Chapter card**

```yaml
ARCHITECTURE: "each set is a builder returning a group and an update(t)"
INTEGRATION: "film.js chooses the set by name; the light preset matches it"
```

```yaml
CONCEPT:        a set is a function that returns a group plus an update(t) and a list of occluders
PURPOSE:        reusable, deterministic places
INPUTS:         environment context (THREE, material factory, mode), options
DECISION:       reuse a set; add a new one only when the story needs a new place
ALGORITHM:      [ground, boundary (walls or skyline), mid-ground furniture, small detail, practical lights, ambient motion]
IMPLEMENTATION: sets.js
DO:             three depth layers; seeded scatter; instancing for repeats; declare tall objects as occluders
DON'T:          box-only rooms; an empty horizon; detail nobody sees
DIAGNOSTICS:    wide shot from 3 azimuths; look for edges of the world
ACCEPTANCE:     validator reports no face hidden behind scenery
```

## 11.1 Sets provided

| name | contents | good for |
|---|---|---|
| studio | seamless backdrop | explanation, catalogs |
| rooftop | tiles, brick parapet, water tank, stair house, AC units, string lights, plants, 3-layer skyline | city evening |
| room | plank floor, wall with real window, bed, lamp, rug, posters, bookshelf | home, night |
| park | uneven ground with path, instanced trees and tufts, bench, lamps | outdoors |
| cards | layered ridges, houses, pines, grass, clouds | 2.5D mode |

## 11.2 Adding a set

1. Write `SETS.name = (env, params) => ({ group, update(t), occluders })` following the existing ones.
2. Keep the centre (radius 1.2 m) clear for actors; y = 0 is the floor.
3. Add the name to `SetName` in types.d.ts.
4. Run check and shots.

Terrain: use techniques T01, T03, T13, T60, T65. Streets and layouts: T10. Windows: T11, T14, T24.

**File `src/sets.js`**

<!-- file: src/sets.js part 1/1 -->
````js
// @ts-check
// Environments. Each builder runs ONCE and is cached; shots re-use the same objects.
import * as THREE from 'three';
import { loft, tube } from './geo.js';
import { rng, fbm2, noise1, clamp, lerp } from './core.js';

/** A box with rounded edges: hard 90-degree corners are what make a scene look like programmer art. */
export function roundedBox(w, h, d, r = Math.min(w, h, d) * 0.12) {
  const s = new THREE.Shape(), x = w / 2 - r, y = h / 2 - r;
  s.moveTo(-x, -h / 2); s.lineTo(x, -h / 2); s.quadraticCurveTo(w / 2, -h / 2, w / 2, -y); s.lineTo(w / 2, y);
  s.quadraticCurveTo(w / 2, h / 2, x, h / 2); s.lineTo(-x, h / 2); s.quadraticCurveTo(-w / 2, h / 2, -w / 2, y); s.lineTo(-w / 2, -y);
  s.quadraticCurveTo(-w / 2, -h / 2, -x, -h / 2);
  const g = new THREE.ExtrudeGeometry(s, { depth: Math.max(0.001, d - 2 * r), bevelEnabled: true, bevelSize: r * 0.6, bevelThickness: r, bevelOffset: -r * 0.6, bevelSegments: 2, curveSegments: 4 });
  g.translate(0, 0, -(d - 2 * r) / 2);
  return g;
}
export function canvasTexture(w, h, draw, repeat) {
  const c = document.createElement('canvas'); c.width = w; c.height = h;
  draw(c.getContext('2d'), w, h);
  const t = new THREE.CanvasTexture(c); t.colorSpace = THREE.SRGBColorSpace; t.anisotropy = 4;
  if (repeat) { t.wrapS = t.wrapT = THREE.RepeatWrapping; t.repeat.set(repeat[0], repeat[1]); }
  return t;
}
const css = (n) => '#' + n.toString(16).padStart(6, '0');
/** Base colour plus speckle and seams: keeps large surfaces from reading as flat plastic. */
function surface(base, seed, repeat, seams) {
  return canvasTexture(256, 256, (c, w, h) => {
    c.fillStyle = css(base); c.fillRect(0, 0, w, h);
    const R = rng(seed);
    for (let i = 0; i < 2600; i++) { c.fillStyle = `rgba(${R() > 0.5 ? 255 : 0},${R() > 0.5 ? 240 : 0},${R() > 0.5 ? 225 : 0},${R() * 0.09})`; const s = 1 + R() * 3; c.fillRect(R() * w, R() * h, s, s); }
    if (seams) { c.strokeStyle = 'rgba(0,0,0,0.28)'; c.lineWidth = 3; seams(c, w, h, R); }
  }, repeat);
}

function kit(env) {
  const group = new THREE.Group(), occluders = [], updates = [];
  const add = (geo, material, x = 0, y = 0, z = 0, o = {}) => {
    const m = new THREE.Mesh(geo, material);
    m.position.set(x, y, z); if (o.ry) m.rotation.y = o.ry; if (o.rx) m.rotation.x = o.rx; if (o.rz) m.rotation.z = o.rz;
    m.castShadow = o.cast !== false; m.receiveShadow = o.receive !== false;
    (o.parent || group).add(m); if (o.occlude) occluders.push(m);
    return m;
  };
  const box = (w, h, d, material, x, y, z, o) => add(roundedBox(w, h, d), material, x, y, z, o);
  return { group, occluders, updates, add, box, mat: env.mat, flat: env.flat,
    done: () => ({ group, occluders, update: (t) => updates.forEach((f) => f(t)) }) };
}

/** Many identical objects, one draw call. place(i, dummy) positions each copy. */
export function instances(geo, material, count, place, colors) {
  const m = new THREE.InstancedMesh(geo, material, count), d = new THREE.Object3D();
  for (let i = 0; i < count; i++) { d.position.set(0, 0, 0); d.rotation.set(0, 0, 0); d.scale.set(1, 1, 1); place(i, d); d.updateMatrix(); m.setMatrixAt(i, d.matrix); if (colors) m.setColorAt(i, new THREE.Color(colors(i))); }
  m.computeBoundingSphere(); m.castShadow = m.receiveShadow = true;
  return m;
}

function skyline(k, o) {
  const R = rng(o.seed);
  const windows = (lit) => canvasTexture(64, 128, (c) => {
    c.fillStyle = '#000'; c.fillRect(0, 0, 64, 128);
    for (let y = 6; y < 122; y += 11) for (let x = 6; x < 58; x += 10) if (R() < lit) { c.fillStyle = R() > 0.3 ? '#ffd98a' : '#a8d4ff'; c.fillRect(x, y, 6, 7); }
  });
  const layers = [{ z: -13, n: 13, h: [1.5, 5], c: 0x4b4666 }, { z: -20, n: 15, h: [3, 8.5], c: 0x5a5478 }, { z: -30, n: 17, h: [5, 13], c: 0x6d668a }];
  layers.forEach((L, li) => {
    for (let i = 0; i < L.n; i++) {
      const w = 1.4 + R() * 1.8, h = lerp(L.h[0], L.h[1], R()), x = (i - L.n / 2) * 2.3 + R(), z = L.z - R() * 2;
      const base = k.mat(L.c, { roughness: 0.95 });
      const lit = new THREE.MeshStandardMaterial({ color: L.c, roughness: 0.95, emissive: 0xffffff, emissiveMap: windows(o.lit), emissiveIntensity: 0.9 - li * 0.2 });
      const side = [lit, lit, base, base, lit, lit];
      const m = k.add(new THREE.BoxGeometry(w, h + 6, 1.6), side, x, h / 2 - 3, z, { cast: false });
      if (R() > 0.55) k.add(new THREE.CylinderGeometry(0.03, 0.03, 1, 6), base, 0, (h + 6) / 2 + 0.5, 0, { parent: m, cast: false });
    }
  });
}

export const SETS = {
  studio(env) {
    const k = kit(env);
    k.add(new THREE.CircleGeometry(14, 64), k.mat(0xcfc6b4, { roughness: 0.95 }), 0, 0, 0, { rx: -Math.PI / 2, cast: false });
    return k.done();
  },

  rooftop(env, p = {}) {
    const k = kit(env), R = rng(p.seed || 7);
    const tiles = surface(0x857b76, 3, [7, 7], (c, w, h) => { c.strokeRect(0, 0, w, h); c.beginPath(); c.moveTo(0, h / 2); c.lineTo(w, h / 2); c.stroke(); });
    k.add(new THREE.PlaneGeometry(14, 12), k.mat(0xffffff, { map: tiles, roughness: 0.92 }), 0, 0, 0, { rx: -Math.PI / 2, cast: false });
    const brick = k.mat(0xffffff, { map: surface(0x8c4f3d, 9, [6, 1], (c, w, h) => { for (let y = 0; y <= h; y += 42) { c.beginPath(); c.moveTo(0, y); c.lineTo(w, y); c.stroke(); for (let x = (y / 42) % 2 ? 0 : 42; x < w; x += 84) { c.beginPath(); c.moveTo(x, y); c.lineTo(x, y + 42); c.stroke(); } } }), roughness: 0.95 });
    const cope = k.mat(0xc8bba6, { roughness: 0.8 });
    k.box(14, 0.8, 0.3, brick, 0, 0.4, -4.2); k.box(14.2, 0.12, 0.46, cope, 0, 0.86, -4.2);
    for (const x of [-7, 7]) { k.box(0.3, 0.8, 9, brick, x, 0.4, 0); k.box(0.46, 0.12, 9, cope, x, 0.86, 0); }
    // water tank on legs
    const wood = k.mat(0x7a5a41, { roughness: 0.9 }), metal = k.mat(0x54565c, { roughness: 0.45, metalness: 0.6 });
    const tank = k.add(new THREE.LatheGeometry([[0, 0], [0.82, 0], [0.86, 0.1], [0.86, 1.25], [0.8, 1.32], [0.45, 1.62], [0, 1.78]].map((q) => new THREE.Vector2(q[0], q[1])), 28), wood, -3.1, 1.15, -2.9, { occlude: true });
    for (const y of [0.2, 0.68, 1.16]) k.add(new THREE.TorusGeometry(0.865, 0.022, 8, 40), metal, 0, y, 0, { rx: Math.PI / 2, parent: tank });
    for (const [x, z] of [[-0.55, -0.55], [0.55, -0.55], [-0.55, 0.55], [0.55, 0.55]]) k.add(new THREE.CylinderGeometry(0.05, 0.05, 1.15, 10), metal, -3.1 + x, 0.57, -2.9 + z);
    // stair housing with a real doorway
    const wall = k.mat(0xb59a84, { roughness: 0.92 });
    k.box(1.9, 2.3, 1.4, wall, 3.6, 1.15, -3.1, { occlude: true }); k.box(2.1, 0.14, 1.6, cope, 3.6, 2.37, -3.1);
    k.box(0.82, 1.75, 0.07, k.mat(0x3f5a63, { roughness: 0.5 }), 3.35, 0.9, -2.39); k.add(new THREE.SphereGeometry(0.035, 12, 10), metal, 3.63, 0.9, -2.33);
    const lamp = k.add(new THREE.SphereGeometry(0.07, 14, 10), k.flat(0xffd58a), 3.35, 1.97, -2.33, { cast: false });
    const glow = new THREE.PointLight(0xffc070, 2.2, 5, 2); glow.position.copy(lamp.position).z += 0.2; k.group.add(glow);
    for (let i = 0; i < 3; i++) { const x = 1.1 + i * 0.75, v = k.box(0.55, 0.34, 0.5, metal, x, 0.17, -3.75);
      for (let j = -2; j <= 2; j++) k.box(0.45, 0.02, 0.02, k.mat(0x2e3035), 0, j * 0.055, 0.26, { parent: v }); }
    // string lights sagging between two posts
    const posts = [-2.2, 2.3];
    for (const x of posts) k.add(new THREE.CylinderGeometry(0.035, 0.05, 2.7, 10), metal, x, 1.35, -3.9);
    const wire = Array.from({ length: 9 }, (_, i) => { const u = i / 8; return [lerp(posts[0], posts[1], u), 2.65 - Math.sin(u * Math.PI) * 0.42, -3.9]; });
    k.add(tube(wire, [0.008, 0.008], 5, 40), k.mat(0x1d1a18), 0, 0, 0, { cast: false });
    const bulbs = k.flat(0xffdf9e);
    for (let i = 1; i < 12; i++) { const u = i / 12; k.add(new THREE.SphereGeometry(0.045, 10, 8), bulbs, lerp(posts[0], posts[1], u), 2.58 - Math.sin(u * Math.PI) * 0.42, -3.9, { cast: false }); }
    for (let i = 0; i < 5; i++) { // potted plants break the straight lines
      const x = -6 + R() * 2 + (i > 2 ? 9.5 : 0), z = -3.6 + R() * 0.6;
      k.add(new THREE.CylinderGeometry(0.2, 0.14, 0.34, 16), k.mat(0xb4623f), x, 0.17, z);
      for (let j = 0; j < 14; j++) { const a = R() * Math.PI * 2, r = 0.1 + R() * 0.24;
        k.add(tube([[0, 0.3, 0], [Math.cos(a) * r * 0.5, 0.5 + R() * 0.2, Math.sin(a) * r * 0.5], [Math.cos(a) * r, 0.42 + R() * 0.2, Math.sin(a) * r]], [0.012, 0.05, 0.004], 5, 8), k.mat(j % 3 ? 0x4f7a45 : 0x6a9653), x, 0, z); }
    }
    skyline(k, { seed: 21, lit: p.lit ?? 0.45 });
    return k.done();
  },

  room(env, p = {}) {
    const k = kit(env), R = rng(p.seed || 5);
    const planks = surface(0x9a6e4a, 4, [3, 3], (c, w, h) => { for (let x = 0; x <= w; x += 64) { c.beginPath(); c.moveTo(x, 0); c.lineTo(x, h); c.stroke(); } });
    k.add(new THREE.PlaneGeometry(9, 8), k.mat(0xffffff, { map: planks, roughness: 0.7 }), 0, 0, 0, { rx: -Math.PI / 2, cast: false });
    const wall = k.mat(0xffffff, { map: surface(p.wall || 0x7e8aa0, 8, [2, 2]), roughness: 0.95 });
    const back = new THREE.Shape([[-4.5, 0], [4.5, 0], [4.5, 3.4], [-4.5, 3.4]].map((q) => new THREE.Vector2(q[0], q[1])));
    back.holes.push(new THREE.Path([[0.5, 1.0], [2.3, 1.0], [2.3, 2.5], [0.5, 2.5]].map((q) => new THREE.Vector2(q[0], q[1])))); // a real window opening
    k.add(new THREE.ExtrudeGeometry(back, { depth: 0.18, bevelEnabled: false }), wall, 0, 0, -2.6, { occlude: true });
    k.box(0.2, 3.4, 8, wall, -4.5, 1.7, 1.4, { occlude: true });
    const trim = k.mat(0xe6dcc8, { roughness: 0.6 });
    for (const [w, h, x, y] of [[1.96, 0.09, 1.4, 0.98], [1.96, 0.09, 1.4, 2.53], [0.09, 1.6, 0.48, 1.75], [0.09, 1.6, 2.32, 1.75], [0.05, 1.5, 1.4, 1.75], [1.8, 0.05, 1.4, 1.75]]) k.box(w, h, 0.1, trim, x, y, -2.4);
    k.box(9, 0.14, 0.05, trim, 0, 0.07, -2.39);
    k.add(new THREE.PlaneGeometry(6, 4), k.flat(p.outside || 0x1c2a55), 1.4, 1.8, -3.6, { cast: false, receive: false });
    k.add(new THREE.CircleGeometry(0.17, 32), k.flat(0xfff3c8), 1.85, 2.15, -3.55, { cast: false, receive: false });
    // bed
    const wood = k.mat(0x6b4630, { roughness: 0.65 }), sheet = k.mat(0xf0e8d8, { roughness: 0.9 }), quilt = k.mat(p.quilt || 0x6b76a0, { roughness: 0.95 });
    const bx = -2.6, bz = -1.2;
    k.box(1.5, 0.28, 2.3, wood, bx, 0.22, bz); k.box(1.55, 0.9, 0.12, wood, bx, 0.55, bz - 1.18);
    k.box(1.4, 0.2, 2.2, sheet, bx, 0.45, bz); k.box(1.5, 0.14, 1.45, quilt, bx, 0.58, bz + 0.4);
    k.box(0.8, 0.17, 0.42, sheet, bx, 0.62, bz - 0.78, { rx: -0.15 });
    // nightstand and lamp with a warm pool of light
    k.box(0.46, 0.52, 0.42, wood, -1.45, 0.26, -2.1); k.add(new THREE.CylinderGeometry(0.09, 0.11, 0.04, 20), k.mat(0x3a3a40), -1.45, 0.54, -2.1);
    k.add(new THREE.CylinderGeometry(0.015, 0.015, 0.28, 10), k.mat(0x3a3a40), -1.45, 0.7, -2.1);
    k.add(new THREE.CylinderGeometry(0.11, 0.19, 0.22, 24, 1, true), new THREE.MeshStandardMaterial({ color: 0xf2c98a, emissive: 0xffa94a, emissiveIntensity: 0.9, side: THREE.DoubleSide }), -1.45, 0.9, -2.1, { cast: false });
    const lamp = new THREE.PointLight(0xffb060, 4, 6, 2); lamp.position.set(-1.45, 0.92, -2.05); k.group.add(lamp);
    k.updates.push((t) => { lamp.intensity = 4 * (0.96 + 0.08 * noise1(t * 3, 4)); });
    k.add(new THREE.CircleGeometry(1.15, 48), k.mat(0xb6594a, { roughness: 1 }), 0.1, 0.006, 0.2, { rx: -Math.PI / 2, cast: false });
    for (const [x, y, w, h, c] of [[-1.0, 2.1, 0.55, 0.72, 0xd9a441], [-0.25, 1.95, 0.42, 0.42, 0x8b8a5c], [3.2, 2.0, 0.6, 0.8, 0xa8432f]]) { k.box(w, h, 0.04, wood, x, y, -2.39); k.box(w - 0.09, h - 0.09, 0.02, k.mat(c), x, y, -2.36); }
    for (const y of [0.35, 0.85, 1.35]) { k.box(0.95, 0.05, 0.3, wood, 3.3, y, -2.25);
      let x = 2.9; while (x < 3.68) { const w = 0.04 + R() * 0.05, h = 0.22 + R() * 0.17; k.box(w, h, 0.22, k.mat([0xa8432f, 0x3d5a6c, 0xd9a441, 0x8b8a5c, 0xe6dac0][Math.floor(R() * 5)]), x + w / 2, y + 0.025 + h / 2, -2.25); x += w + 0.008; } }
    for (const x of [2.83, 3.77]) k.box(0.05, 1.6, 0.3, wood, x, 0.8, -2.25);
    return k.done();
  },

  park(env, p = {}) {
    const k = kit(env), R = rng(p.seed || 11);
    const geo = new THREE.PlaneGeometry(60, 60, 120, 120); geo.rotateX(-Math.PI / 2);
    const pos = geo.attributes.position, col = [], a = new THREE.Color(0x6e8f4a), b = new THREE.Color(0x93ab5c), path = new THREE.Color(0xc2a878);
    for (let i = 0; i < pos.count; i++) {
      const x = pos.getX(i), z = pos.getZ(i), away = clamp((Math.hypot(x, z) - 6) / 14);
      pos.setY(i, fbm2(x * 0.09, z * 0.09, 4, 2) * 5 * away * away); // flat where actors stand, hills far away
      const c = a.clone().lerp(b, fbm2(x * 0.7, z * 0.7, 3, 5));
      c.lerp(path, clamp(1 - (Math.abs(x - Math.sin(z * 0.35) * 0.9) - 0.85) / 0.35) * (1 - away));
      col.push(c.r, c.g, c.b);
    }
    geo.setAttribute('color', new THREE.Float32BufferAttribute(col, 3)); geo.computeVertexNormals();
    k.add(geo, k.mat(0xffffff, { vertexColors: true, roughness: 1 }), 0, 0, 0, { cast: false });
    // trees: two shared meshes, instanced
    const spots = [];
    while (spots.length < 34) { const x = -18 + R() * 36, z = -20 + R() * 17; if (Math.abs(x) > 2.6 || z < -7) spots.push([x, z, 0.75 + R() * 0.8, R() * 6.3]); }
    const trunk = loft([[0, 0.14], [0.3, 0.1], [1.0, 0.085], [1.45, 0.05]].map(([y, r]) => ({ c: [0, y, 0], rx: r, rz: r })), { seg: 9 });
    k.group.add(instances(trunk, k.mat(0x6d4c34, { roughness: 1 }), spots.length, (i, d) => { const [x, z, s] = spots[i]; d.position.set(x, 0, z); d.scale.setScalar(s); }));
    const leaf = new THREE.IcosahedronGeometry(0.55, 3), lp = leaf.attributes.position, v = new THREE.Vector3();
    for (let i = 0; i < lp.count; i++) { v.fromBufferAttribute(lp, i); v.multiplyScalar(1 + 0.3 * fbm2(v.x * 4 + 3, v.y * 4 + v.z * 3, 3, 9) - 0.12); lp.setXYZ(i, v.x, v.y, v.z); }
    leaf.computeVertexNormals();
    const clumps = [[0, 1.75, 0, 1], [0.36, 1.5, 0.1, 0.72], [-0.34, 1.55, -0.08, 0.78], [0.05, 2.2, 0.05, 0.66]];
    clumps.forEach(([cx, cy, cz, cs], j) => k.group.add(instances(leaf, k.mat(0xffffff, { roughness: 1 }), spots.length, (i, d) => {
      const [x, z, s, rot] = spots[i]; d.position.set(x + Math.cos(rot) * cx * s, cy * s, z + Math.sin(rot) * cx * s + cz * s); d.rotation.y = rot + j; d.scale.setScalar(cs * s);
    }, (i) => [0x4f7f3d, 0x618f42, 0x3f6f3c, 0x7a9c45][(i + j) % 4])));
    const tuft = tube([[0, 0, 0], [0.012, 0.07, 0], [0.035, 0.12, 0.01]], [0.009, 0.006, 0.001], 4, 5);
    k.group.add(instances(tuft, k.mat(0x7fa04f), 900, (i, d) => { const x = -6 + R() * 12, z = -6 + R() * 10; d.position.set(Math.abs(x - Math.sin(z * 0.35) * 0.9) < 1.2 ? x + 3 : x, 0, z); d.rotation.y = R() * 6.3; d.scale.setScalar(0.6 + R()); }));
    const wood = k.mat(0x8a5f3c, { roughness: 0.75 }), iron = k.mat(0x2f3338, { roughness: 0.5, metalness: 0.5 });
    const bench = new THREE.Group(); bench.position.set(-2.2, 0, -2.3); bench.rotation.y = 0.35; k.group.add(bench);
    for (let i = 0; i < 3; i++) { k.box(1.5, 0.045, 0.12, wood, 0, 0.45, -0.14 + i * 0.14, { parent: bench }); k.box(1.5, 0.11, 0.035, wood, 0, 0.62 + i * 0.13, -0.25, { parent: bench }); }
    for (const x of [-0.68, 0.68]) for (const z of [-0.2, 0.16]) k.box(0.06, 0.45, 0.06, iron, x, 0.22, z, { parent: bench });
    for (const [x, z] of [[2.4, -2.8], [-3.6, -6]]) { k.add(new THREE.CylinderGeometry(0.04, 0.065, 2.6, 12), iron, x, 1.3, z); k.add(new THREE.SphereGeometry(0.15, 18, 14), k.flat(0xffe8ae), x, 2.68, z, { cast: false }); k.add(new THREE.ConeGeometry(0.22, 0.15, 18), iron, x, 2.86, z); }
    return k.done();
  },

  /** 2.5D layered paper world: flat silhouettes at different depths. The perspective camera makes the parallax. */
  cards(env, p = {}) {
    const k = kit(env), R = rng(p.seed || 3);
    const card = (pts, color, z, depth = 0.04, x = 0, y = 0) => {
      const s = new THREE.Shape(pts.map((q) => new THREE.Vector2(q[0], q[1])));
      return k.add(new THREE.ExtrudeGeometry(s, { depth, bevelEnabled: false }), k.mat(color), x, y, z);
    };
    const ridge = (w, base, amp, seed, step = 0.5) => { const pts = [[-w / 2, -2]]; for (let x = -w / 2; x <= w / 2; x += step) pts.push([x, base + fbm2(x * 0.16, 0, 3, seed) * amp]); pts.push([w / 2, -2]); return pts; };
    k.add(new THREE.PlaneGeometry(60, 30), k.mat(p.ground || 0xb99a6b, { roughness: 1 }), 0, 0, 0, { rx: -Math.PI / 2, cast: false });
    card(ridge(70, 3.4, 6, 4), 0x8f86a8, -22); card(ridge(55, 1.8, 4.4, 8), 0x776f93, -15); card(ridge(40, 0.7, 2.8, 15, 0.35), 0x5f7a6c, -9);
    for (let i = 0; i < 9; i++) { const x = -10 + i * 2.4 + R(), h = 1.1 + R() * 1.1, w = 1 + R() * 0.6, z = -6.5 - R();
      card([[-w / 2, 0], [w / 2, 0], [w / 2, h], [0, h + 0.55], [-w / 2, h]], [0xc98a62, 0xd9b36c, 0xa8667a, 0x8a9a8a][i % 4], z, 0.05, x);
      for (let j = 0; j < 2; j++) k.add(new THREE.PlaneGeometry(0.17, 0.22), k.flat(0xffe3a0), x - w * 0.2 + j * w * 0.4, h * 0.6, z + 0.06, { cast: false }); }
    const pine = [[-0.55, 0.35], [-0.16, 0.35], [-0.42, 0.9], [-0.1, 0.9], [-0.3, 1.45], [0, 2.0], [0.3, 1.45], [0.1, 0.9], [0.42, 0.9], [0.16, 0.35], [0.55, 0.35], [0.09, 0.3], [0.09, 0], [-0.09, 0], [-0.09, 0.3]];
    for (let i = 0; i < 12; i++) { let x = -9 + R() * 18; if (Math.abs(x) < 1.6) x += x < 0 ? -1.8 : 1.8; card(pine, i % 2 ? 0x3f6455 : 0x52765d, -2.6 - R() * 3, 0.06, x, 0).scale.setScalar(0.65 + R() * 0.5); }
    for (let i = 0; i < 16; i++) { const x = (i % 2 ? 1 : -1) * (1.25 + R() * 2.4), blade = [[-0.04, 0], [0, 0.34], [0.02, 0.12], [0.1, 0.27], [0.08, 0.08], [0.17, 0.14], [0.14, 0]];
      card(blade, 0x46553a, 0.7 + R() * 1.2, 0.02, x).scale.setScalar(0.7 + R()); }
    const clouds = [];
    for (let i = 0; i < 7; i++) { const g = new THREE.Group(); g.position.set(-16 + i * 5 + R() * 2, 6 + R() * 5, -25); k.group.add(g);
      for (let j = 0; j < 4; j++) k.add(new THREE.CircleGeometry(0.5 + R() * 0.55, 24), k.flat(0xf6e6d6), j * 0.7 - 1, (j % 2) * 0.28, j * 0.01, { parent: g, cast: false }); clouds.push(g); }
    k.updates.push((t) => clouds.forEach((c, i) => { c.position.x = -16 + i * 5 + ((t * 0.18 + i) % 5); }));
    return k.done();
  },
};
export function buildSet(env, spec) {
  const { type, ...params } = typeof spec === 'string' ? { type: spec } : spec;
  if (!SETS[type]) throw new Error(`Unknown set "${type}". Valid: ${Object.keys(SETS).join(', ')}`);
  return SETS[type](env, params);
}
````

**File `src/look.js`**

<!-- file: src/look.js part 1/1 -->
````js
// @ts-check
// Renderer, materials, light rigs, sky and lens effects.
import * as THREE from 'three';
import { RoomEnvironment } from 'three/addons/environments/RoomEnvironment.js';
import { DEG } from './core.js';

export function makeRenderer(canvas, w, h) {
  const r = new THREE.WebGLRenderer({ canvas, antialias: true, preserveDrawingBuffer: true });
  r.setPixelRatio(1); r.setSize(w, h, false);
  r.outputColorSpace = THREE.SRGBColorSpace;
  r.toneMapping = THREE.ACESFilmicToneMapping;
  r.shadowMap.enabled = true;
  // r182+ made PCFShadowMap soft and deprecated PCFSoftShadowMap on WebGLRenderer.
  r.shadowMap.type = parseInt(THREE.REVISION, 10) >= 182 ? THREE.PCFShadowMap : THREE.PCFSoftShadowMap;
  return r;
}

/** One material per colour+options: less memory, fewer state changes, identical surfaces stay identical. */
export function materialFactory(mode) {
  const cache = new Map();
  const steps = new THREE.DataTexture(new Uint8Array([110, 110, 110, 255, 190, 190, 190, 255, 255, 255, 255, 255]), 3, 1);
  steps.minFilter = steps.magFilter = THREE.NearestFilter; steps.needsUpdate = true;
  const get = (key, make) => { if (!cache.has(key)) cache.set(key, make()); return cache.get(key); };
  const mat = (color, o = {}) => {
    const make = () => {
      if (mode !== '2.5d') return new THREE.MeshStandardMaterial({ color, roughness: 0.75, metalness: 0, ...o });
      const { roughness, metalness, ...rest } = o;
      return new THREE.MeshToonMaterial({ color, gradientMap: steps, ...rest });
    };
    return o.map || o.transparent || o.emissiveMap || o.normalMap ? make() : get(`m${color}${JSON.stringify(o)}`, make);
  };
  const flat = (color) => get(`f${color}`, () => new THREE.MeshBasicMaterial({ color, side: THREE.DoubleSide, toneMapped: false }));
  return { mat, flat };
}

/** Ink line for 2.5D mode: a slightly inflated back-face copy of every character mesh. */
export function addOutline(character, thickness = 0.0045) {
  const ink = new THREE.MeshBasicMaterial({ color: 0x2b1d18, side: THREE.BackSide });
  ink.onBeforeCompile = (s) => { s.vertexShader = s.vertexShader.replace('#include <begin_vertex>', `vec3 transformed = position + normalize(normal) * ${thickness.toFixed(5)};`); };
  const meshes = [];
  character.root.traverse((o) => { if (o.isMesh && !o.userData.ink && o.material.isMeshToonMaterial && !o.material.transparent) meshes.push(o); });
  for (const m of meshes) {
    let line;
    if (m.isSkinnedMesh) { line = new THREE.SkinnedMesh(m.geometry, ink); line.bind(m.skeleton, m.bindMatrix); line.frustumCulled = false; }
    else line = new THREE.Mesh(m.geometry, ink);
    line.userData.ink = true;
    (m.isSkinnedMesh ? m.parent : m).add(line);
  }
}

export const LIGHTS = {
  day: { sun: [0xfff2dc, 2.6], dir: [35, 48], hemi: [0xbfd8ff, 0x8a7a66, 0.9], rim: [0xcfe4ff, 1.0], top: 0x5d92d6, bottom: 0xd9e9f5, fog: [0xd5e4f0, 14, 70], exposure: 1.0, env: 0.25 },
  golden: { sun: [0xffb870, 3.0], dir: [55, 17], hemi: [0xffd9b0, 0x6a4a3a, 0.8], rim: [0xffc890, 1.6], top: 0x6f78b8, bottom: 0xffc083, fog: [0xf2b98a, 12, 65], exposure: 1.0, env: 0.2 },
  dusk: { sun: [0xff9a6a, 1.9], dir: [-50, 14], hemi: [0x8c8fd0, 0x3a2b38, 1.0], rim: [0x8fb4ff, 1.8], top: 0x1d2352, bottom: 0xe08a6c, fog: [0x8a6680, 12, 60], exposure: 1.05, env: 0.18 },
  night: { sun: [0xc2d0ff, 1.7], dir: [-28, 34], hemi: [0x5565a0, 0x4a3328, 1.35], rim: [0xaac8ff, 1.7], top: 0x060a1c, bottom: 0x23315e, fog: [0x1a2347, 10, 55], exposure: 1.1, env: 0.12 },
  indoor: { sun: [0xffe6c4, 2.0], dir: [30, 38], hemi: [0xfff0da, 0x5a4636, 1.0], rim: [0x9fc0ff, 0.9], top: 0x3a3450, bottom: 0x6a5a68, fog: [0x4a3c44, 16, 50], exposure: 1.0, env: 0.22 },
  studio: { sun: [0xffffff, 2.2], dir: [28, 36], hemi: [0xffffff, 0x777066, 1.1], rim: [0xdfeaff, 1.0], top: 0xcfc8ba, bottom: 0xe7e0d2, fog: [0xe0d9cb, 20, 80], exposure: 1.0, env: 0.2 },
};
export function lightByName(name) {
  const l = LIGHTS[name];
  if (!l) throw new Error(`Unknown light "${name}". Valid: ${Object.keys(LIGHTS).join(', ')}`);
  return l;
}

/** Sky dome + key, fill and rim lights + fog. apply() is called once per frame with a preset name. */
export function makeLightRig(renderer, scene) {
  const sun = new THREE.DirectionalLight(), rim = new THREE.DirectionalLight(), hemi = new THREE.HemisphereLight();
  sun.castShadow = true; sun.shadow.mapSize.set(1536, 1536); sun.shadow.bias = -0.0003; sun.shadow.normalBias = 0.018; sun.shadow.radius = 3;
  Object.assign(sun.shadow.camera, { left: -3.2, right: 3.2, top: 3.2, bottom: -3.2, near: 0.5, far: 30 });
  const skyMat = new THREE.ShaderMaterial({
    side: THREE.BackSide, depthWrite: false, fog: false,
    uniforms: { top: { value: new THREE.Color() }, bottom: { value: new THREE.Color() } },
    vertexShader: 'varying vec3 vP; void main(){ vP = position; gl_Position = projectionMatrix * modelViewMatrix * vec4(position,1.0); }',
    fragmentShader: 'uniform vec3 top; uniform vec3 bottom; varying vec3 vP; void main(){ float h = clamp(normalize(vP).y * 2.2, 0.0, 1.0); gl_FragColor = vec4(mix(bottom, top, h), 1.0); \n#include <colorspace_fragment>\n }',
  });
  const sky = new THREE.Mesh(new THREE.SphereGeometry(200, 24, 16), skyMat);
  const pmrem = new THREE.PMREMGenerator(renderer);
  scene.environment = pmrem.fromScene(new RoomEnvironment(), 0.04).texture;
  scene.add(sun, sun.target, rim, rim.target, hemi, sky);
  scene.fog = new THREE.Fog(0, 10, 60);
  return {
    sun, sky,
    /** focus = what the shadow map is centred on; camera azimuth keeps the key and rim on the same sides */
    apply(name, focus, camAz = 0) {
      const l = lightByName(name);
      sun.color.set(l.sun[0]); sun.intensity = l.sun[1]; hemi.color.set(l.hemi[0]); hemi.groundColor.set(l.hemi[1]); hemi.intensity = l.hemi[2];
      rim.color.set(l.rim[0]); rim.intensity = l.rim[1];
      const place = (light, az, el, d) => { light.position.set(focus.x + Math.sin(az * DEG) * Math.cos(el * DEG) * d, focus.y + Math.sin(el * DEG) * d, focus.z + Math.cos(az * DEG) * Math.cos(el * DEG) * d); light.target.position.copy(focus); light.target.updateMatrixWorld(); };
      place(sun, l.dir[0] + camAz * 0.5, l.dir[1], 10);
      place(rim, camAz + 180 - l.dir[0], 30, 10);
      skyMat.uniforms.top.value.set(l.top); skyMat.uniforms.bottom.value.set(l.bottom);
      scene.fog.color.set(l.fog[0]); scene.fog.near = l.fog[1]; scene.fog.far = l.fog[2];
      renderer.toneMappingExposure = l.exposure; scene.environmentIntensity = l.env;
    },
  };
}

/**
 * Depth of field: ONE scene render, blur computed at half size, then mixed back by distance from focus.
 * (three's BokehPass renders the scene twice and blurs at full size: about twice as slow without a GPU.)
 */
export function makeLens(renderer, scene, camera, w, h) {
  let full = null, half = null, blur = null, mix_ = null;
  const quad = (fragmentShader, uniforms) => {
    const material = new THREE.ShaderMaterial({ uniforms, depthTest: false, depthWrite: false,
      vertexShader: 'varying vec2 vUv; void main(){ vUv = uv; gl_Position = vec4(position.xy, 0.0, 1.0); }', fragmentShader });
    const s = new THREE.Scene(), m = new THREE.Mesh(new THREE.PlaneGeometry(2, 2), material); m.frustumCulled = false; s.add(m);
    const c = new THREE.OrthographicCamera(-1, 1, 1, -1, 0, 1);
    return { uniforms, draw(target) { renderer.setRenderTarget(target); renderer.render(s, c); renderer.setRenderTarget(null); } };
  };
  const COC = `uniform sampler2D tDepth; uniform float near, far, focus, strength;
    float coc(vec2 uv){ float d = texture2D(tDepth, uv).x, z = (near*far)/(far - d*(far-near)); return clamp(abs(z - focus)/z * strength * 2.2, 0.0, 1.0); }`;
  return (focusDist, strength) => {
    if (strength <= 0) { renderer.setRenderTarget(null); renderer.render(scene, camera); return; }
    if (!full) {
      full = new THREE.WebGLRenderTarget(w, h, { type: THREE.HalfFloatType, samples: 4 });
      full.depthTexture = new THREE.DepthTexture(w, h);
      half = new THREE.WebGLRenderTarget(w >> 1, h >> 1, { type: THREE.HalfFloatType });
      const shared = () => ({ tDepth: { value: full.depthTexture }, near: { value: 0.1 }, far: { value: 100 }, focus: { value: 3 }, strength: { value: 1 } });
      blur = quad(`varying vec2 vUv; uniform sampler2D tColor; uniform vec2 px; ${COC}
        void main(){ float radius = coc(vUv) * 16.0; vec3 sum = texture2D(tColor, vUv).rgb; float n = 1.0;
          for (int i = 0; i < 24; i++) { float a = float(i)*2.39996, d = sqrt((float(i)+0.5)/24.0)*radius;
            vec2 p = vUv + vec2(cos(a), sin(a))*d*px; float k = smoothstep(d*0.5, d, coc(p)*16.0 + 0.5);
            sum += texture2D(tColor, p).rgb*k; n += k; }
          gl_FragColor = vec4(sum/n, 1.0); }`, { tColor: { value: full.texture }, px: { value: new THREE.Vector2(2 / w, 2 / h) }, ...shared() });
      mix_ = quad(`varying vec2 vUv; uniform sampler2D tSharp, tSoft; ${COC}
        void main(){ gl_FragColor = vec4(mix(texture2D(tSharp, vUv).rgb, texture2D(tSoft, vUv).rgb, smoothstep(0.04, 0.3, coc(vUv))), 1.0);
          #include <tonemapping_fragment>
          #include <colorspace_fragment>
        }`, { tSharp: { value: full.texture }, tSoft: { value: half.texture }, ...shared() });
    }
    for (const q of [blur, mix_]) { q.uniforms.near.value = camera.near; q.uniforms.far.value = camera.far; q.uniforms.focus.value = focusDist; q.uniforms.strength.value = strength; }
    renderer.setRenderTarget(full); renderer.render(scene, camera);
    blur.draw(half); mix_.draw(null);
  };
}

/** Grade, vignette, fades and captions are drawn in 2D on top: cheap, sharp and easy to check. */
export function finish(ctx, glCanvas, { w, h, t, words, fade = 0, flash = 0, grade = null }) {
  ctx.globalCompositeOperation = 'source-over'; ctx.globalAlpha = 1;
  ctx.drawImage(glCanvas, 0, 0, w, h);
  if (grade) { ctx.globalCompositeOperation = 'soft-light'; ctx.globalAlpha = grade[1]; ctx.fillStyle = grade[0]; ctx.fillRect(0, 0, w, h); ctx.globalCompositeOperation = 'source-over'; ctx.globalAlpha = 1; }
  const v = ctx.createRadialGradient(w / 2, h * 0.46, h * 0.28, w / 2, h * 0.5, h * 0.68);
  v.addColorStop(0, 'rgba(0,0,0,0)'); v.addColorStop(1, 'rgba(8,4,12,0.42)');
  ctx.fillStyle = v; ctx.fillRect(0, 0, w, h);
  if (flash > 0) { ctx.fillStyle = `rgba(255,250,235,${flash})`; ctx.fillRect(0, 0, w, h); }
  if (fade > 0) { ctx.fillStyle = `rgba(0,0,0,${fade})`; ctx.fillRect(0, 0, w, h); }
  captions(ctx, words, t, w, h);
}

/** Up to three words at a time; the spoken word is highlighted. */
export function captions(ctx, words, t, w, h) {
  if (!words?.length) return;
  const chunks = [];
  for (const word of words) {
    const last = chunks[chunks.length - 1];
    if (!last || last.length >= 3 || last[0].line !== word.line || /[.!?…,]$/.test(last[last.length - 1].w)) chunks.push([word]);
    else last.push(word);
  }
  const chunk = chunks.find((c, i) => t >= c[0].s - 0.05 && t < (chunks[i + 1] ? Math.min(c[c.length - 1].e + 0.35, chunks[i + 1][0].s - 0.05) : c[c.length - 1].e + 0.35));
  if (!chunk) return;
  let size = Math.round(h * 0.044);
  const font = () => `900 ${size}px Inter, "DejaVu Sans", Arial, sans-serif`;
  const text = chunk.map((c) => c.w.toUpperCase());
  ctx.font = font();
  while (ctx.measureText(text.join(' ')).width > w * 0.86 && size > 30) { size -= 4; ctx.font = font(); }
  const space = ctx.measureText(' ').width, total = ctx.measureText(text.join(' ')).width;
  let x = (w - total) / 2;
  const y = h * 0.775;
  ctx.textAlign = 'left'; ctx.textBaseline = 'middle'; ctx.lineJoin = 'round';
  chunk.forEach((c, i) => {
    ctx.lineWidth = size * 0.2; ctx.strokeStyle = 'rgba(20,12,10,0.92)'; ctx.strokeText(text[i], x, y);
    ctx.fillStyle = t >= c.s - 0.05 && t < c.e + 0.02 ? '#ffd23f' : '#ffffff'; ctx.fillText(text[i], x, y);
    x += ctx.measureText(text[i]).width + space;
  });
}
````

# Chapter 12 - Topology, Geometry Integrity, Deformation

**Chapter card**

```yaml
DECISION: "repair the builder, never hide a fault with camera or effects"
ARCHITECTURE: "validation lives in geo.js and stage.js"
INTEGRATION: "check runs the validation on the final film"
DIAGNOSTICS: "non-finite values, zero-area faces, weights not summing to 1, pinching at joints"
```

```yaml
CONCEPT:        a mesh is valid when its numbers, faces and weights are all sane
PURPOSE:        stop invisible faults from becoming visible ones
INPUTS:         BufferGeometry
ALGORITHM:      [finite positions, indices in range, no zero-area triangles, unit normals, weights sum to 1]
IMPLEMENTATION: geometryProblems() in geo.js, run by stage.validate()
DO:             add rings where a surface bends (elbow, knee, waist)
DON'T:          bend a tube that has no rings at the joint
ACCEPTANCE:     validator reports no geometry FAIL
```

| Symptom | Cause | Detection | Repair |
|---|---|---|---|
| black patches | inverted normals | still with one light | fix winding, computeVertexNormals |
| line down the model | seam normals not welded | close still | weld first and last column |
| candy-wrapper elbow | weights jump 0 to 1 | bend pose catalog | blend over 2-3 rings |
| spikes when posed | index or weight points to wrong bone | pose catalog | check bone names in ring weights |
| flickering surface | two faces in the same place | dolly shot | offset by 2 mm |
| mesh disappears | stale bounding sphere | edge-of-frame still | recompute or frustumCulled=false |

Deformation test set (run after any body change): `catalog poses` with crossed, cheer, crouch, sit, shrug, facepalm, kneel, lie.

# Chapter 13 - Character Rigging and Biomechanics

**Chapter card**

```yaml
CONCEPT: "bones move a continuous skin; contacts are solved, not guessed"
PURPOSE: "natural joints and planted feet"
INPUTS: "pose names or channel values, contact flags"
DECISION: "angles for gestures, two-bone IK for hands and feet that must touch something"
ALGORITHM: "blend pose channels -> bake feet -> solve IK -> set bones"
ARCHITECTURE: "library.js values -> perform.js -> skeleton"
IMPLEMENTATION: "src/perform.js, src/body.js"
INTEGRATION: "film.js keys say when a pose starts to change and how long it takes"
DO: "raise dur when a limb snaps"
DON'T: "slide a planted foot"
DIAGNOSTICS: "check reports sliding, unreachable floor and pops"
ACCEPTANCE: "0 FAIL and every WARN looked at"
```

```yaml
MODULE_06:
  what_you_learn: how bones, weights, IK and limits make motion that cannot break
  why: most bad animation is bad rig control
  problem: raw rotation numbers have confusing signs
  decision: authors use NAMED channels in degrees; the rig converts them
  procedure: [hierarchy, bind pose, weights, channel mapping, IK for contacts, limits, tests]
  code: body.js SKELETON, perform.js
  correct_result: feet stay planted; elbows and knees bend the natural way
  incorrect_result: sliding, popping, backwards knees
  detection: validator (sliding > 12 mm, turn > 24 degrees per frame, unreachable floor)
  repair: longer dur, different pose, move the character
  completion: [check passes, catalog inspected]
```

## 13.1 Rig facts

```yaml
hierarchy: "root > hips > spine > chest > neck > head; chest > (l|r)Arm > Fore > Hand; hips > (l|r)Thigh > Shin > Foot"
naming: "l and r are the CHARACTER's left and right; left is +X"
bind_pose: all rotations identity, arms down
transforms: "root carries world position and facing; hips carry height and lean"
weights: "up to 4 bones per vertex, normalised to 1"
rotations: quaternions, fixed multiplication order (arm = Z(out) * X(-raise) * Y(twist))
```

## 13.2 Channels (degrees unless noted)

| channel | positive means |
|---|---|
| lRaise / rRaise | arm forward and up |
| lOut / rOut | arm away from the side |
| lTwist / rTwist | forearm swings outward (negative = across the chest) |
| lElbow / rElbow | bend (0..150) |
| lWrist, lShrug | wrist bend, shoulder up |
| lThigh, lThighOut, lKnee, lAnkle | leg forward, out, knee bend, foot |
| lean, side, torsoTwist | torso forward, sideways, turn |
| nod, turn, tilt | head down, turn, tilt |
| hipsX/Y/Z, roll | metres / whole-body roll |
| plantL/R, footLx/Lz | foot planted (1) and stance offset in metres |
| lIK/rIK, lTo/rTo | 0..1 blend and target name for the hand |

Limits to respect: elbow 0..150, knee 0..150, thigh -30..110, nod -35..40, turn -70..70.

## 13.3 IK targets

chin, mouth, cheek, forehead, temple, belly, hip, cross, crossHigh, hug, hugHigh, underElbow, heart. Use IK when a hand must TOUCH something; use angles otherwise. Feet are always IK when planted.

## 13.4 Weight diagnostics

`geometryProblems` checks weights; visually, bend each joint to its limit and look for pinching. Performer code (FK, IK, foot planting):

**File `src/perform.js`**

<!-- file: src/perform.js part 1/1 -->
````js
// @ts-check
// Turns a list of keys into a body state for ANY time t. No memory between frames, so frames can be
// rendered in any order. A key means: "at this time, START changing to this".
import * as THREE from 'three';
import { clamp, lerp, ease, smooth, noise1, rng, hashStr, DEG } from './core.js';
import { poseByName, faceByName, POSE_NEUTRAL } from './library.js';
import { HANDS, SKELETON } from './body.js';

const X = new THREE.Vector3(1, 0, 0), Y = new THREE.Vector3(0, 1, 0), Z = new THREE.Vector3(0, 0, 1);
const qa = (axis, deg) => new THREE.Quaternion().setFromAxisAngle(axis, deg * DEG);
const qm = (...list) => list.reduce((acc, q) => acc.multiply(q), new THREE.Quaternion());
const BIND = Object.fromEntries(SKELETON.map((b) => [b[0], b[2]]));

/** Overlapping action: the body leads, the extremities arrive later (seconds). */
function lagOf(ch) {
  if (/^(nod|turn|tilt)$/.test(ch)) return 0.07;
  if (/Elbow$|Twist$/.test(ch) && ch !== 'torsoTwist') return 0.07;
  if (/Wrist$|Hand$/.test(ch)) return 0.11;
  if (/(Raise|Out|IK|Shrug)$/.test(ch) && !/Thigh/.test(ch)) return 0.035;
  return 0;
}
const angleLerp = (a, b, u) => a + ((((b - a) % 360) + 540) % 360 - 180) * u;
const WALK_SPEED = 0.85;

/** Footsteps for a straight walk: one foot moves while the other is nailed to the floor. */
function planWalk(from, to, t0, dur) {
  const dx = to[0] - from[0], dz = to[1] - from[1], D = Math.hypot(dx, dz);
  const n = Math.max(2, Math.round(D / 0.46)), steps = [], at = { l: 0, r: 0 };
  for (let k = 1; k <= n + 1; k++) {
    const foot = k % 2 ? 'l' : 'r', target = Math.min(D, (k * D) / n);
    steps.push({ foot, a: at[foot], b: target }); at[foot] = target;
  }
  return { from, dir: D ? [dx / D, dz / D] : [0, 1], D, stride: D / n, steps, t0, dur, heading: Math.atan2(dx, dz) / DEG };
}
function walkAt(w, t) {
  const p = clamp((t - w.t0) / w.dur) * w.steps.length, k = Math.min(w.steps.length - 1, Math.floor(p)), f = clamp(p - k);
  const d = { l: 0, r: 0 }, lift = { l: 0, r: 0 };
  for (let i = 0; i < k; i++) d[w.steps[i].foot] = w.steps[i].b;
  const s = w.steps[k]; d[s.foot] = lerp(s.a, s.b, smooth(f)); lift[s.foot] = 0.085 * Math.sin(Math.PI * f) * (s.b > s.a ? 1 : 0);
  return { d, lift, root: (d.l + d.r) / 2, swing: f > 0 && f < 1 ? s.foot : null };
}

/** A jump: crouch, leave the floor on a parabola, land and absorb. u runs 0..1 over the key. */
function jumpAt(u, h) {
  if (u <= 0 || u >= 1) return { y: 0, dip: 0, air: 0 };
  if (u < 0.24) return { y: 0, dip: -0.2 * Math.sin((u / 0.24) * Math.PI * 0.5) ** 2, air: 0 };
  if (u < 0.78) { const w = (u - 0.24) / 0.54; return { y: 4 * h * w * (1 - w), dip: -0.2 * Math.max(0, 1 - w * 5), air: smooth(Math.min(w, 1 - w) * 5) }; }
  const v = (u - 0.78) / 0.22; return { y: 0, dip: -0.17 * Math.sin(v * Math.PI), air: 0 };
}

export class Performer {
  /** @param {any} char from makeCharacter @param {any[]} keys resolved keys, each with numeric .t, sorted */
  constructor(char, keys, duration = 120) {
    this.char = char; this.keys = keys; this.seed = hashStr(char.name);
    const first = keys[0] || { t: 0 };
    this.start = { pos: first.pos || [0, 0], facing: first.facing || 0 };
    // walks are planned once, from wherever the actor stands when the walk begins
    let pos = this.start.pos;
    this.walks = [];
    for (const k of keys.slice(1)) {
      if (k.walkTo) { const dur = k.dur ?? Math.max(0.8, Math.hypot(k.walkTo[0] - pos[0], k.walkTo[1] - pos[1]) / WALK_SPEED);
        const w = planWalk(pos, k.walkTo, k.t, dur); w.key = k; this.walks.push(w); pos = k.walkTo; }
      else if (k.pos) pos = k.pos;
    }
    const R = rng(this.seed); this.blinks = [];
    for (let t = 0.6 + R() * 2; t < duration; t += 2.2 + R() * 2.4) this.blinks.push(t);
    this.feetTrack = null;
  }

  /** Where this stance wants one foot, in the world. side: +1 left, -1 right. */
  stanceFoot(b, side) {
    const P = side > 0 ? 'L' : 'R', sc = this.char.scale, f = b.facing * DEG;
    const x = side * (0.102 + b.pose['foot' + P + 'x']) * sc, z = b.pose['foot' + P + 'z'] * sc;
    return { x: b.pos[0] + x * Math.cos(f) + z * Math.sin(f), z: b.pos[1] - x * Math.sin(f) + z * Math.cos(f), yaw: b.facing };
  }

  /**
   * Feet have memory (a planted foot stays where it is), so they are simulated ONCE from the start of
   * the shot with a fixed time step and then looked up. Rendering stays independent of frame order.
   * Rule: a planted foot never moves. If the body wants it elsewhere, it takes a step.
   */
  bakeFeet(start, end) {
    const dt = 1 / 60, n = Math.ceil((end - start) / dt) + 2, track = [];
    const first = this.bodyState(start);
    const feet = { l: { ...this.stanceFoot(first, 1), lift: 0 }, r: { ...this.stanceFoot(first, -1), lift: 0 } };
    let step = null, walkStep = -1, walkRef = null;
    for (let i = 0; i < n; i++) {
      const t = start + i * dt, b = this.bodyState(t);
      if (b.walk) {
        const { w } = b.walk, k = Math.min(w.steps.length - 1, Math.floor(clamp((t - w.t0) / w.dur) * w.steps.length));
        const st = w.steps[k], side = st.foot === 'l' ? 1 : -1, F = feet[st.foot];
        if (k !== walkStep || w !== walkRef) {
          for (const q of [feet.l, feet.r]) q.lift = 0;
          walkStep = k; walkRef = w;
          const half = 0.095 * this.char.scale;
          F.from = { x: F.x, z: F.z, yaw: F.yaw };
          F.to = { x: w.from[0] + w.dir[0] * st.b + w.dir[1] * half * side, z: w.from[1] + w.dir[1] * st.b - w.dir[0] * half * side, yaw: w.heading };
        }
        const u = smooth(clamp(clamp((t - w.t0) / w.dur) * w.steps.length - k));
        F.x = lerp(F.from.x, F.to.x, u); F.z = lerp(F.from.z, F.to.z, u); F.yaw = angleLerp(F.from.yaw, F.to.yaw, u);
        F.lift = 0.085 * Math.sin(Math.PI * clamp(clamp((t - w.t0) / w.dur) * w.steps.length - k));
        step = null;
      } else {
        const free = { l: b.pose.plantL < 0.5 || b.jumpY > 0.002, r: b.pose.plantR < 0.5 || b.jumpY > 0.002 };
        for (const [s, side] of [['l', 1], ['r', -1]]) if (free[s]) { Object.assign(feet[s], this.stanceFoot(b, side), { lift: 0 }); if (step?.s === s) step = null; }
        if (!step) {
          let worst = null;
          for (const [s, side] of [['l', 1], ['r', -1]]) {
            const want = this.stanceFoot(b, side), err = Math.hypot(want.x - feet[s].x, want.z - feet[s].z) + Math.abs(angleLerp(0, want.yaw - feet[s].yaw, 1)) * 0.0022;
            feet[s].lift = 0;
            if (!free[s] && err > 0.04 && (!worst || err > worst.err)) worst = { s, side, err };
          }
          if (worst) {
            const dur = 0.24, later = this.bodyState(t + dur);
            step = { s: worst.s, t0: t, dur, from: { ...feet[worst.s] }, to: this.stanceFoot(later, worst.side) };
          }
        }
        if (step) {
          const u = clamp((t + dt - step.t0) / step.dur), F = feet[step.s];
          F.x = lerp(step.from.x, step.to.x, smooth(u)); F.z = lerp(step.from.z, step.to.z, smooth(u)); F.yaw = angleLerp(step.from.yaw, step.to.yaw, smooth(u));
          F.lift = u >= 1 ? 0 : 0.05 * Math.sin(Math.PI * u);
          if (u >= 1) step = null;
        }
      }
      track.push([feet.l.x, feet.l.z, feet.l.lift, feet.l.yaw, feet.r.x, feet.r.z, feet.r.lift, feet.r.yaw]);
    }
    this.feetTrack = { start, dt, track };
  }

  /** Pure: everything about this actor at time t, feet included. */
  state(t) {
    const b = this.bodyState(t);
    if (!this.feetTrack) this.bakeFeet(this.keys[0]?.t ?? 0, (this.keys[0]?.t ?? 0) + 1);
    const { start, dt, track } = this.feetTrack;
    const x = clamp((t - start) / dt, 0, track.length - 1), i = Math.floor(x), j = Math.min(i + 1, track.length - 1), u = x - i;
    const at = (k) => lerp(track[i][k], track[j][k], u);
    const feet = { l: { x: at(0), z: at(1), lift: at(2), yaw: at(3) }, r: { x: at(4), z: at(5), lift: at(6), yaw: at(7) } };
    const planted = {};
    for (const s of ['l', 'r']) planted[s] = feet[s].lift < 0.002 && b.jumpY < 0.002 && b.pose[s === 'l' ? 'plantL' : 'plantR'] > 0.999;
    if (b.walk) {
      const sep = Math.hypot(feet.l.x - feet.r.x, feet.l.z - feet.r.z) / this.char.scale;
      b.pose.hipsY -= 0.81 - Math.sqrt(0.81 ** 2 - (Math.min(sep, 0.72) / 2) ** 2) + 0.012;
    }
    return { ...b, feet, planted };
  }

  /** Pure: the body without the feet. */
  bodyState(t) {
    const first = this.keys[0] || {};
    const pose = { ...(first.pose ? poseByName(first.pose) : POSE_NEUTRAL), ...(first.channels || {}) };
    const hands = { l: [...HANDS[pose.lHand]], r: [...HANDS[pose.rHand]] };
    const targets = { l: [[pose.lTo, 1]], r: [[pose.rTo, 1]] };
    let face = { ...faceByName(first.face || 'normal'), ...(first.faceMod || {}) };
    let pos = [...this.start.pos], facing = this.start.facing, look = first.look ?? null, lookW = first.look ? 1 : 0;
    let jump = { y: 0, dip: 0, air: 0 }, blink = 0, walk = null;

    for (let i = 1; i < this.keys.length; i++) {
      const k = this.keys[i];
      if (t < k.t) break;
      const since = t - k.t;
      if (k.pose || k.channels) {
        const dur = k.dur ?? 0.45, target = { ...(k.pose ? poseByName(k.pose) : pose), ...(k.channels || {}) };
        const uOf = (ch) => ease(k.ease || 'inout', (since - lagOf(ch) * Math.min(1, dur / 0.45)) / dur);
        for (const s of ['l', 'r']) {
          const uh = clamp(uOf(s + 'Hand'));
          const shape = HANDS[target[s + 'Hand']];
          if (!shape) throw new Error(`Unknown hand shape "${target[s + 'Hand']}". Valid: ${Object.keys(HANDS).join(', ')}`);
          hands[s] = hands[s].map((c, j) => lerp(c, shape[j], uh));
          const ui = clamp(uOf(s + 'IK'));
          if (target[s + 'IK'] > 0 && ui > 0) { if (pose[s + 'IK'] < 0.02) targets[s] = [[target[s + 'To'], 1]]; else targets[s].push([target[s + 'To'], ui]); }
        }
        for (const ch of Object.keys(pose)) {
          if (typeof pose[ch] !== 'number') continue;
          if (!(ch in target)) throw new Error(`Unknown body channel "${ch}"`);
          pose[ch] = lerp(pose[ch], target[ch], uOf(ch));
        }
        for (const ch of Object.keys(k.channels || {})) if (!(ch in POSE_NEUTRAL)) throw new Error(`Unknown body channel "${ch}". Valid: ${Object.keys(POSE_NEUTRAL).join(', ')}`);
      }
      if (k.face || k.faceMod) {
        const dur = k.faceDur ?? 0.24, u = ease(k.faceEase || 'out', since / dur);
        const target = { ...(k.face ? faceByName(k.face) : face), ...(k.faceMod || {}) };
        for (const ch of Object.keys(face)) face[ch] = typeof face[ch] === 'number' ? lerp(face[ch], target[ch], u) : (u >= 0.5 ? target[ch] : face[ch]);
        if (k.face) blink = Math.max(blink, 1 - Math.abs(since - dur * 0.45) / 0.09); // a blink hides the change of shape
      }
      if (k.walkTo) {
        const w = this.walks.find((x) => x.key === k);
        const g = walkAt(w, t);
        pos = [w.from[0] + w.dir[0] * g.root, w.from[1] + w.dir[1] * g.root];
        facing = angleLerp(facing, w.heading, ease('inout', since / 0.3));
        if (t < w.t0 + w.dur) walk = { ...g, w };
      } else if (k.pos) pos = [...k.pos];
      if (k.facing !== undefined) {
        const delay = k.walkTo ? this.walks.find((x) => x.key === k).dur : 0, u = ease('inout', (since - delay) / (k.turnDur ?? 0.45));
        facing = angleLerp(facing, k.facing, u);
      }
      if (k.jump) jump = jumpAt(since / (k.dur ?? 0.9), k.jump);
      if (k.look !== undefined) { const u = ease('inout', since / 0.3); if (k.look === null) lookW = lerp(lookW, 0, u); else { look = k.look; lookW = lerp(lookW, 1, u); } }
    }
    for (const b of this.blinks) blink = Math.max(blink, 1 - Math.abs(t - b) / 0.085);

    // --- life: nothing alive is ever perfectly still
    const s1 = (this.seed % 97) / 9, breath = Math.sin((t * Math.PI * 2) / 3.7 + s1);
    const idle = this.keys.reduce((v, k) => (k.t <= t && k.idle !== undefined ? k.idle : v), 1);
    pose.lean += 0.7 * breath * idle; pose.lShrug += 0.05 * breath * idle; pose.rShrug += 0.05 * breath * idle;
    pose.side += (noise1(t * 0.35, this.seed) - 0.5) * 2.2 * idle;
    pose.tilt += (noise1(t * 0.55, this.seed + 1) - 0.5) * 4 * idle; pose.turn += (noise1(t * 0.45, this.seed + 2) - 0.5) * 4.5 * idle;
    pose.lOut += 1.2 * breath * idle; pose.rOut += 1.2 * breath * idle;

    if (walk) {
      const { w, d } = walk, phase = clamp((d.r - d.l) / (w.stride || 1), -1, 1);
      pose.lRaise += 24 * phase; pose.rRaise -= 24 * phase; pose.lElbow += 14; pose.rElbow += 14; pose.lean += 4; pose.torsoTwist += 5 * phase;
    }
    pose.hipsY += jump.dip;
    if (jump.air > 0) {
      pose.plantL *= 1 - jump.air; pose.plantR *= 1 - jump.air;
      pose.lThigh += 26 * jump.air; pose.lKnee += 52 * jump.air; pose.rThigh += 10 * jump.air; pose.rKnee += 34 * jump.air; // tuck, do not dangle
    }
    return { pose, hands, targets, face, pos, facing, look, lookW, blink: clamp(blink), jumpY: jump.y, walk };
  }

  /** Where the camera should look. Derived from the state, not from bones, so it never jitters. */
  anchor(st, part) {
    const s = this.char.scale, h = { body: 0.93, waist: 1.14, chest: 1.36, head: 1.665, eyes: 1.67, feet: 0.15 }[part];
    if (h === undefined) throw new Error(`Unknown camera part "${part}"`);
    const bend = Math.sin(clamp(st.pose.lean, -40, 60) * DEG) * Math.max(0, h - 1.0);
    const y = (h + st.pose.hipsY * (part === 'feet' ? 0 : 1)) * s + st.jumpY, f = st.facing * DEG;
    return new THREE.Vector3(st.pos[0] + Math.sin(f) * bend * s, y, st.pos[1] + Math.cos(f) * bend * s);
  }

  /** Write a state onto the skeleton. ctx.lookPoint(name) resolves look targets. */
  apply(st, t, ctx) {
    const { bones: B, root, head, scale } = this.char, p = st.pose;
    root.rotation.set(0, st.facing * DEG, p.roll * DEG, 'YXZ');
    root.position.set(st.pos[0], st.jumpY + Math.abs(Math.sin(p.roll * DEG)) * 0.14, st.pos[1]);
    B.hips.position.set(BIND.hips[0] + p.hipsX, BIND.hips[1] + p.hipsY, BIND.hips[2] + p.hipsZ);
    B.hips.quaternion.copy(qm(qa(Y, p.torsoTwist * 0.3), qa(Z, -p.side * 0.3)));
    for (const b of [B.spine, B.chest]) b.quaternion.copy(qm(qa(X, p.lean * 0.5), qa(Y, p.torsoTwist * 0.35), qa(Z, -p.side * 0.35)));
    B.neck.quaternion.copy(qm(qa(Y, p.turn * 0.4), qa(X, p.nod * 0.4), qa(Z, -p.tilt * 0.4)));
    B.head.quaternion.copy(qm(qa(Y, p.turn * 0.6), qa(X, p.nod * 0.6), qa(Z, -p.tilt * 0.6)));
    for (const [s, side] of [['l', 1], ['r', -1]]) {
      const arm = B[s + 'Arm'];
      arm.position.set(side * (0.175 - 0.008 * p[s + 'Shrug']), BIND[s + 'Arm'][1] - BIND.chest[1] + 0.032 * p[s + 'Shrug'], 0);
      arm.quaternion.copy(qm(qa(Z, side * p[s + 'Out']), qa(X, -p[s + 'Raise']), qa(Y, side * p[s + 'Twist'])));
      B[s + 'Fore'].quaternion.copy(qa(X, -clamp(p[s + 'Elbow'], -4, 152)));
      B[s + 'Hand'].quaternion.copy(qa(X, -p[s + 'Wrist']));
      B[s + 'Thigh'].quaternion.copy(qm(qa(Z, side * p[s + 'ThighOut']), qa(X, -p[s + 'Thigh'])));
      B[s + 'Shin'].quaternion.copy(qa(X, clamp(p[s + 'Knee'], -2, 150)));
      B[s + 'Foot'].quaternion.copy(qa(X, p[s + 'Ankle']));
      B[s + 'Hand'].userData.hand.set(st.hands[s]);
    }
    root.updateMatrixWorld(true);
    const rootQ = root.getWorldQuaternion(new THREE.Quaternion());
    // --- feet: planted feet are placed in the WORLD, then the leg is solved to reach them
    const fwd = new THREE.Vector3(0, 0, 1).applyQuaternion(rootQ);
    for (const [s, side] of [['l', 1], ['r', -1]]) {
      const P = s === 'l' ? 'L' : 'R', w = p['plant' + P];
      if (w <= 0.001) continue;
      const F = st.feet[s], target = new THREE.Vector3(F.x, 0.085 * scale + F.lift, F.z);
      this.solve(B[s + 'Thigh'], B[s + 'Shin'], B[s + 'Foot'], target, fwd.clone().addScaledVector(X.clone().applyQuaternion(rootQ), side * 0.12), w, 1);
      const flat = qm(qa(Y, F.yaw + side * 7), qa(X, F.lift * 260));
      const want = B[s + 'Shin'].getWorldQuaternion(new THREE.Quaternion()).invert().multiply(flat);
      B[s + 'Foot'].quaternion.slerp(want, w);
      B[s + 'Foot'].updateMatrixWorld(true);
    }
    // --- look at a point: the neck takes what it can, the eyes take the rest
    let lookX = st.face.lookX, lookY = st.face.lookY;
    if (st.look !== null && st.lookW > 0.001) {
      const point = ctx.lookPoint(st.look);
      const head3 = B.head.getWorldPosition(new THREE.Vector3()).add(new THREE.Vector3(0, 0.15 * scale, 0));
      const dir = point.clone().sub(head3).normalize().applyQuaternion(B.chest.getWorldQuaternion(new THREE.Quaternion()).invert());
      const yaw = Math.atan2(dir.x, dir.z) / DEG, pitch = -Math.asin(clamp(dir.y, -1, 1)) / DEG;
      const ny = clamp(yaw, -62, 62) * 0.8, np = clamp(pitch, -30, 34) * 0.7, w = st.lookW;
      B.neck.quaternion.slerp(qm(qa(Y, ny * 0.45), qa(X, (np + p.nod) * 0.4), qa(Z, -p.tilt * 0.4)), w);
      B.head.quaternion.slerp(qm(qa(Y, ny * 0.55), qa(X, (np + p.nod) * 0.6), qa(Z, -p.tilt * 0.6)), w);
      lookX = lerp(lookX, clamp((yaw - ny) / 28, -1, 1), w); lookY = lerp(lookY, clamp((np - pitch) / 22, -1, 1), w);
    }
    root.updateMatrixWorld(true);
    // --- hands to face/body: solved after the head is final, so hands follow it
    for (const [s, side] of [['l', 1], ['r', -1]]) {
      const w = clamp(p[s + 'IK']);
      if (w <= 0.001) continue;
      let target = null;
      for (const [name, u] of st.targets[s]) { const q = this.handPoint(name, side); target = target ? target.lerp(q, u) : q; }
      const low = /^(hip|belly|hug|underElbow)/.test(st.targets[s][st.targets[s].length - 1][0]);
      const pole = new THREE.Vector3(side * (low ? 1 : 0.75), low ? -0.25 : -1, low ? -0.45 : -0.15).applyQuaternion(rootQ);
      this.solve(B[s + 'Arm'], B[s + 'Fore'], B[s + 'Hand'], target, pole, w, -1);
    }
    root.updateMatrixWorld(true);
    head.apply({ ...st.face, lookX, lookY }, t, st.blink);
  }

  /** Named places a wrist can go to. Offsets are metres in the named bone's space; x is mirrored. */
  handPoint(name, side) {
    const T = {
      chin: ['head', 0.03, -0.075, 0.13], mouth: ['head', 0.05, -0.02, 0.17], cheek: ['head', 0.115, 0.0, 0.12],
      forehead: ['head', 0.035, 0.09, 0.17], temple: ['head', 0.15, 0.11, 0.09], belly: ['spine', 0.08, -0.02, 0.15],
      hip: ['hips', 0.185, 0.085, 0.015], cross: ['chest', -0.07, -0.02, 0.155], crossHigh: ['chest', -0.09, 0.035, 0.175],
      hug: ['chest', -0.14, 0.02, 0.13], hugHigh: ['chest', -0.15, 0.09, 0.11], underElbow: ['chest', -0.1, -0.06, 0.16],
      heart: ['chest', 0.02, 0.06, 0.17],
    }[name];
    if (!T) throw new Error(`Unknown hand target "${name}"`);
    return this.char.bones[T[0]].localToWorld(new THREE.Vector3(side * T[1], T[2], T[3]));
  }

  /** Analytic two-bone IK. kind: +1 knee, -1 elbow. weight blends from the current (FK) rotation. */
  solve(upper, lower, end, target, pole, weight, kind) {
    const s = this.char.scale, a = lower.position.length() * s, b = end.position.length() * s;
    const r = upper.getWorldPosition(new THREE.Vector3());
    const dir = target.clone().sub(r), d = clamp(dir.length(), Math.abs(a - b) + 0.002, a + b - 0.002);
    dir.normalize();
    const cos = clamp((a * a + d * d - b * b) / (2 * a * d), -1, 1);
    const perp = pole.clone().addScaledVector(dir, -pole.dot(dir)).normalize();
    const mid = r.clone().addScaledVector(dir, a * cos).addScaledVector(perp, a * Math.sqrt(1 - cos * cos));
    const tip = r.clone().addScaledVector(dir, d);
    const basis = (yv, xv) => { const x = xv.clone().addScaledVector(yv, -xv.dot(yv)).normalize(); return new THREE.Matrix4().makeBasis(x, yv, x.clone().cross(yv)); };
    const y0 = lower.position.clone().normalize(), y1 = mid.clone().sub(r).normalize();
    const hinge = y1.clone().cross(perp.clone().negate()).multiplyScalar(kind); // local +X of the upper bone
    const world = new THREE.Quaternion().setFromRotationMatrix(basis(y1, hinge).multiply(basis(y0, X).transpose()));
    const q = upper.parent.getWorldQuaternion(new THREE.Quaternion()).invert().multiply(world);
    upper.quaternion.slerp(q, weight); upper.updateMatrixWorld(true);
    const uq = upper.getWorldQuaternion(new THREE.Quaternion()).invert();
    const want = tip.clone().sub(mid).normalize().applyQuaternion(uq);
    const q2 = new THREE.Quaternion().setFromUnitVectors(end.position.clone().normalize(), want);
    lower.quaternion.slerp(q2, weight); lower.updateMatrixWorld(true);
  }
}
````

# Chapter 14 - Human Motion, Emotion, Performance

**Chapter card**

```yaml
ARCHITECTURE: "face keys and pose keys are separate tracks on the same clock"
INTEGRATION: "anchor reactions to the word that causes them"
```

```yaml
CONCEPT:        a pose never appears; the body travels to it
PURPOSE:        natural motion and readable emotion
INPUTS:         keys in film.js
DECISION:       what changes first (eyes), second (head), third (body), last (hands, hair)
ALGORITHM:      fold all keys up to t; each channel moves with its own small lag and easing
IMPLEMENTATION: Performer.bodyState/state
DO:             anticipation before big actions, settle after, blink across face swaps
DON'T:          switch whole poses between two frames (unless a comedic cut is intended)
DIAGNOSTICS:    validator pop warnings; sheet at 0.1 s steps over the action
ACCEPTANCE:     every change has at least 3 visibly different in-between frames
```

## 14.1 Movement phases

| phase | meaning | how in the kit |
|---|---|---|
| intent | eyes and head go first | `look` key 0.15-0.3 s before the pose key |
| anticipation | small move the opposite way | `ease: antic` |
| weight transfer | hips move over the supporting foot | automatic in steps; `hipsX` |
| primary | main action | pose key, dur 0.4-0.7 |
| contact | hand or foot arrives | IK target, `planted` |
| impact | emphasis | T42 hit stop, camera shake, flash |
| follow-through | overshoot and lag | `ease: back` or `spring`; channel lag is automatic |
| settling | return to rest, breathing | automatic idle |

## 14.2 Emotion transition procedure

```yaml
1: eyes look at the cause
2: after 0.1-0.2 s face changes (faceDur 0.2-0.35)
3: after 0.1 s body starts (dur 0.45-0.7)
4: hands arrive last
5: hold at least 0.6 s so it can be read
```

```js
actors: { leo: [
  { pos: [0, 0], pose: 'relaxed', face: 'normal' },                      // calm
  { after: 0.6, look: [1.6, 2.4, 2] },                                   // sees it
  { after: 0.2, face: 'surprised', faceDur: 0.25 },                      // face first
  { after: 0.1, pose: 'shockBack', ease: 'antic', dur: 0.55 },           // then body
  { after: 0.9, face: 'embarrassed', pose: 'facepalm', dur: 0.7 },       // recovery, not a snap
] }
```

## 14.3 Pose catalogue

All of these exist as `pose:` names: stand, relaxed, pockets, hips, crossed, explain, present, point, pointUp, wave, shrug, think, facepalm, cheeks, coverMouth, hugSelf, salute, shockBack, slouch, dejected, shout, rage, laughBack, crouch, sneak, cover, cheer, victory, grab, brace, stride, jumpTuck, starJump, sit, kneel, lie

Hand shapes (`lHand`/`rHand`): relax, open, fist, grab, point, thumb, peace, flat.

New pose: add to `POSES` in library.js using channels (13.2), run `catalog poses review/poses.jpg yourName`, LOOK, adjust. To copy a reference image: note torso lean, head tilt, each arm (up? out? bent?), where each hand touches, leg stance; translate each observation into one channel.

## 14.4 Walking and jumping

`walkTo` plans steps (about 0.46 m), alternates feet, lifts 8.5 cm, swings arms and drops the hips with stride. Speed below 1.3 m/s reads as natural. `jump: 0.42` adds crouch, airtime and landing. After a walk, give a `facing` value if the character should turn to camera.

## 14.5 Animation validation list

- [ ] no planted foot slides  - [ ] no joint pop (or judged intentional)  - [ ] hands do not pass through body
- [ ] eyes look at something  - [ ] face matches the words  - [ ] no frozen stretch longer than 1.5 s without intent

**File `src/library.js`**

<!-- file: src/library.js part 1/1 -->
````js
// @ts-check
// The acting library: every face and body pose by name. Films only ever refer to these names.
import { FACE_NEUTRAL } from './face.js';

/** Face presets: partial overrides of FACE_NEUTRAL. brT > 0 = angry (inner ends down), < 0 = sad/worried. */
export const FACES = {
  normal: {},
  happy: { smile: 0.8, open: 0.25, teeth: 1, tongue: 0.5, brY: 0.25, lidB: 0.2, blush: 0.2 },
  laugh: { shape: 'happy', smile: 1, open: 0.95, mw: 1.1, teeth: 1, tongue: 1, brY: 0.4, blush: 0.35 },
  excited: { eye: 1.2, pupil: 1.25, smile: 0.9, open: 0.7, mw: 1.05, teeth: 1, tongue: 0.8, brY: 0.8, marks: ['sparkle'] },
  confident: { lidT: 0.34, smile: 0.55, skew: 0.8, brA: 0.6, brT: 0.25, mw: 0.85 },
  smug: { lidT: 0.55, lidB: 0.15, smile: 0.5, skew: 1, brA: 0.7, lookX: 0.45 },
  cool: { lidT: 0.5, smile: 0.35, skew: 0.5, brY: -0.1 },
  proud: { shape: 'closed', smile: 0.55, brY: 0.35, mw: 0.9 },
  relieved: { shape: 'closed', smile: 0.5, brT: -0.4, brY: 0.2, open: 0.12, mw: 0.6 },
  romantic: { shape: 'heart', smile: 0.7, open: 0.3, blush: 0.8, brY: 0.4, marks: ['hearts'] },
  starstruck: { shape: 'star', smile: 0.9, open: 0.6, teeth: 1, brY: 0.8, blush: 0.3 },
  flirty: { shape: 'wink', smile: 0.6, skew: 0.7, blush: 0.3, tongue: 0.6, open: 0.18 },
  determined: { brT: 0.75, brY: -0.3, lidT: 0.24, smile: -0.15, mw: 0.9 },
  serious: { brT: 0.3, brY: -0.25, lidT: 0.3, smile: -0.08, mw: 0.75 },
  angry: { brT: 1, brY: -0.45, lidT: 0.3, smile: -0.7, open: 0.3, teeth: 1, mw: 0.9, vein: 0.5 },
  pissed: { brT: 0.9, brY: -0.5, lidT: 0.45, smile: -0.5, mw: 0.65, vein: 0.6 },
  rage: { brT: 1.2, brY: -0.5, eye: 1.25, pupil: 0.45, smile: -0.8, open: 1.1, mw: 1.25, teeth: 1, tongue: 0.7, vein: 1, gloom: 0.3 },
  annoyed: { lidT: 0.5, brT: 0.45, brA: 0.4, smile: -0.35, skew: -0.5, lookX: -0.6, mw: 0.65 },
  irritated: { brT: 0.6, lidT: 0.4, smile: -0.3, open: 0.14, teeth: 1, mw: 0.85, vein: 0.4 },
  frustrated: { brT: 0.7, shape: 'x', smile: -0.6, open: 0.45, teeth: 1, wave: 0.6, sweat: 0.5 },
  disgusted: { brT: 0.5, brA: -0.7, lidT: 0.45, lidB: 0.4, smile: -0.6, skew: 0.9, wave: 0.4, open: 0.16, tongue: 0.8, gloom: 0.3 },
  fear: { eye: 1.35, pupil: 0.55, brY: 0.8, brT: -0.8, open: 0.5, mw: 0.7, smile: -0.5, wave: 0.7, sweat: 0.6 },
  scared: { eye: 1.25, pupil: 0.65, brY: 0.55, brT: -0.7, open: 0.25, smile: -0.45, wave: 0.9, sweat: 0.4 },
  horror: { eye: 1.55, pupil: 0.3, brY: 1, brT: -0.6, open: 1.2, mw: 0.85, smile: -0.7, gloom: 1, sweat: 0.6 },
  shock: { eye: 1.45, pupil: 0.35, brY: 1.1, open: 1.1, mw: 0.75, smile: -0.1, sweat: 0.5, marks: ['exclaim'] },
  surprised: { eye: 1.3, pupil: 0.8, brY: 0.95, open: 0.65, mw: 0.55, smile: 0 },
  incredulous: { eye: 1.15, brA: 1, brY: 0.2, lidT: 0.2, smile: -0.2, open: 0.2, mw: 0.55, skew: 0.5 },
  confused: { brA: 0.9, brT: -0.2, smile: -0.2, skew: -0.8, lookY: 0.4, mw: 0.5, marks: ['question'] },
  huh: { brA: 0.7, eye: 1.05, open: 0.22, mw: 0.4, smile: -0.1, marks: ['question'] },
  thinking: { lookX: 0.7, lookY: 0.7, brA: 0.6, smile: -0.05, skew: 0.8, mw: 0.5, marks: ['dots'] },
  hopeful: { eye: 1.2, pupil: 1.35, brT: -0.5, brY: 0.55, smile: 0.5, open: 0.15 },
  shy: { lidT: 0.4, lookX: -0.7, lookY: -0.6, smile: 0.25, mw: 0.45, blush: 0.9, brT: -0.35, brY: 0.2 },
  embarrassed: { eye: 1.05, lookX: 0.7, lookY: -0.3, smile: -0.1, wave: 1, mw: 0.75, blush: 1, sweat: 0.6, brT: -0.6 },
  awkward: { brT: -0.5, brA: 0.3, lookX: 0.8, smile: 0.25, open: 0.2, teeth: 1, wave: 0.45, mw: 1, sweat: 0.8 },
  flustered: { shape: 'spiral', open: 0.45, wave: 0.8, blush: 1, sweat: 0.8, brT: -0.6, brY: 0.5 },
  nervous: { eye: 1.15, pupil: 0.7, lookX: -0.5, brT: -0.65, smile: 0.1, teeth: 1, open: 0.14, wave: 0.5, sweat: 1 },
  sad: { brT: -0.85, brY: 0.1, lidT: 0.38, lookY: -0.45, smile: -0.65, mw: 0.7 },
  crying: { shape: 'closed', brT: -1, brY: 0.35, smile: -0.7, open: 0.75, mw: 0.95, wave: 0.6, tear: 1, blush: 0.5 },
  hurt: { brT: -0.9, lidT: 0.3, pupil: 1.3, smile: -0.5, mw: 0.55, tear: 0.55, lookY: -0.2 },
  bereft: { brT: -1.1, eye: 0.85, lidT: 0.55, lookY: -0.8, smile: -0.8, open: 0.15, mw: 0.6, tear: 0.8, gloom: 0.5 },
  bored: { lidT: 0.55, smile: -0.12, mw: 0.55, lookX: 0.5, brY: -0.15 },
  sleepy: { lidT: 0.78, lidB: 0.15, brY: 0.2, brT: -0.25, smile: 0, open: 0.12, mw: 0.4, marks: ['zzz'] },
  asleep: { shape: 'closed', smile: 0.2, open: 0.1, mw: 0.35, marks: ['zzz'] },
  tired: { lidT: 0.6, brT: -0.45, smile: -0.25, open: 0.16, mw: 0.6, gloom: 0.35 },
  ill: { lidT: 0.55, brT: -0.55, smile: -0.4, wave: 0.8, gloom: 0.8, sweat: 0.7, mw: 0.6 },
  dazed: { shape: 'spiral', open: 0.3, smile: 0.1, wave: 0.7, mw: 0.6 },
  deadInside: { eye: 0.9, pupil: 0.55, lidT: 0.45, smile: -0.05, mw: 0.5, brY: -0.15, gloom: 0.8, lookY: 0 },
  knockedOut: { shape: 'x', open: 0.5, mw: 0.7, tongue: 1, wave: 0.3, smile: -0.2 },
  sarcastic: { lidT: 0.5, brA: 0.9, smile: 0.35, skew: 1, mw: 0.8, lookX: -0.3 },
  silly: { shape: 'wink', smile: 0.8, open: 0.55, tongue: 1.3, brA: 0.5, blush: 0.2 },
  meme: { eye: 1.3, pupil: 0.3, smile: 0.95, open: 0.35, teeth: 1, mw: 1.3, brA: 0.8, lidB: 0.3 },
  crazy: { eye: 1.4, pupil: 0.3, smile: 1, open: 0.8, mw: 1.3, teeth: 1, brA: 1, lookX: 0.2, wave: 0.3 },
  creepy: { eye: 1.2, pupil: 0.3, lidB: 0.45, smile: 1.1, open: 0.2, mw: 1.35, teeth: 1, gloom: 0.7, brY: 0.2 },
  evil: { lidT: 0.45, brT: 1, brY: -0.35, smile: 0.85, open: 0.3, teeth: 1, mw: 1.15, pupil: 0.6, gloom: 0.5 },
  desperate: { eye: 1.3, pupil: 1.2, brT: -1, brY: 0.7, open: 0.85, mw: 1, smile: -0.55, wave: 0.5, tear: 0.6, sweat: 0.6 },
  broken: { eye: 1.2, pupil: 0.25, lidT: 0.2, brT: -0.7, smile: 0.35, open: 0.25, wave: 1, tear: 0.7, gloom: 1 },
  distorted: { eye: 1.6, pupil: 0.3, brA: 1.2, brY: 0.6, open: 1.3, mw: 1.45, smile: -0.5, wave: 1, sweat: 1, gloom: 0.8 },
  triumph: { shape: 'happy', brT: 0.4, brY: 0.3, smile: 1, open: 0.9, mw: 1.15, teeth: 1, tongue: 0.8 },
  hollow: { eye: 1.1, pupil: 0.3, lidT: 0.1, smile: -0.1, mw: 0.4, brT: -0.2, gloom: 1 },
};
export function faceByName(name) {
  const f = FACES[name];
  if (!f) throw new Error(`Unknown face "${name}". Valid: ${Object.keys(FACES).join(', ')}`);
  return { ...FACE_NEUTRAL, ...f };
}

/**
 * Body channels. All angles in degrees and SEMANTIC, so left and right never need sign juggling:
 *   raise  arm swings forward-and-up     out  arm lifts away from the side     twist  turns the elbow plane
 *   elbow  0 straight .. 150 folded      thigh forward kick    knee 0 straight .. 150 folded
 *   lean   bend forward  side tilt to own left  twist turn to own left   nod head down  turn head left  tilt
 */
export const POSE_NEUTRAL = {
  hipsX: 0, hipsY: 0, hipsZ: 0, lean: 1, side: 0, torsoTwist: 0, nod: 0, turn: 0, tilt: 0, roll: 0,
  lRaise: 2, lOut: 7, lTwist: 0, lElbow: 12, lWrist: 0, lShrug: 0,
  rRaise: 2, rOut: 7, rTwist: 0, rElbow: 12, rWrist: 0, rShrug: 0,
  lThigh: 0, lThighOut: 2, lKnee: 0, lAnkle: 0, rThigh: 0, rThighOut: 2, rKnee: 0, rAnkle: 0,
  plantL: 1, plantR: 1, footLx: 0, footLz: 0, footRx: 0, footRz: 0,
  lIK: 0, rIK: 0,
  /** @type {string} */ lTo: 'hip', /** @type {string} */ rTo: 'hip',
  /** @type {string} */ lHand: 'relax', /** @type {string} */ rHand: 'relax',
};
const both = (o) => Object.fromEntries(Object.entries(o).flatMap(([k, v]) => [['l' + k, v], ['r' + k, v]]));
const wide = (x) => ({ footLx: x, footRx: x });

export const POSES = {
  stand: {},
  relaxed: { side: 3, hipsX: 0.025, lOut: 10, rOut: 5, footRz: 0.05, footRx: 0.03, tilt: -3 },
  pockets: { ...both({ Out: 13, Raise: -7, Elbow: 30, Hand: 'fist' }), lean: -3, ...wide(0.03) },
  hips: { ...both({ IK: 1, To: 'hip' }), lean: -3, nod: -3, ...wide(0.06) },
  crossed: { lIK: 1, lTo: 'cross', rIK: 1, rTo: 'crossHigh', lean: -4, nod: -2, ...wide(0.03) },
  explain: { rRaise: 25, rOut: 18, rElbow: 85, rTwist: -35, rHand: 'open', lElbow: 20, tilt: 4 },
  present: { rRaise: 45, rOut: 42, rElbow: 38, rTwist: -40, rHand: 'flat', lOut: 11, tilt: 7, side: -3 },
  point: { rRaise: 86, rOut: 8, rElbow: 4, rHand: 'point', torsoTwist: 9, lOut: 14, lElbow: 30, footRz: 0.1 },
  pointUp: { rRaise: 140, rOut: 22, rElbow: 20, rHand: 'point', nod: -10, lOut: 12 },
  wave: { rOut: 95, rElbow: 95, rTwist: 90, rHand: 'open', tilt: 7, side: -2 },
  shrug: { ...both({ Out: 20, Elbow: 80, Twist: 68, Hand: 'open', Shrug: 1 }), tilt: 10, nod: 3 },
  think: { rIK: 1, rTo: 'chin', rHand: 'relax', lIK: 1, lTo: 'underElbow', tilt: 8, nod: 6, side: 2 },
  facepalm: { rIK: 1, rTo: 'forehead', rHand: 'open', nod: 20, lean: 8, lOut: 9 },
  cheeks: { ...both({ IK: 1, To: 'cheek', Hand: 'open' }), nod: -4, lean: -3 },
  coverMouth: { ...both({ IK: 1, To: 'mouth', Hand: 'flat' }), nod: 6, lean: -5 },
  hugSelf: { lIK: 1, lTo: 'hug', rIK: 1, rTo: 'hugHigh', lean: 7, tilt: 12, nod: 9 },
  salute: { rIK: 1, rTo: 'temple', rHand: 'flat', nod: -3, lean: -3 },
  shockBack: { ...both({ Raise: 28, Out: 46, Elbow: 70, Hand: 'open', Shrug: 1 }), lean: -13, hipsZ: -0.05, nod: -5, footRz: -0.2, ...wide(0.05) },
  slouch: { lean: 16, nod: 15, ...both({ Raise: 9, Out: 3, Shrug: -0.6 }), hipsY: -0.015 },
  dejected: { lean: 32, nod: 32, ...both({ Raise: 30, Out: 3, Elbow: 6, Shrug: -0.8 }), hipsY: -0.07 },
  shout: { lean: -5, nod: -17, ...both({ Raise: -20, Out: 36, Elbow: 38, Hand: 'fist' }), ...wide(0.11), footLz: 0.08 },
  rage: { lean: 15, nod: 9, ...both({ Raise: 18, Out: 28, Elbow: 98, Hand: 'fist', Shrug: 1 }), hipsY: -0.09, ...wide(0.13) },
  laughBack: { lean: -16, nod: -17, ...both({ IK: 1, To: 'belly', Hand: 'relax' }), hipsZ: -0.03, ...wide(0.04) },
  crouch: { hipsY: -0.36, lean: 30, nod: -18, ...both({ Raise: 28, Elbow: 65 }), footLz: 0.09, ...wide(0.08) },
  sneak: { hipsY: -0.17, lean: 24, nod: -12, ...both({ Raise: 38, Elbow: 105, Hand: 'relax', Shrug: 0.6 }), footLz: 0.24, footRz: -0.2 },
  cover: { ...both({ Raise: 125, Out: 24, Elbow: 130, Hand: 'open', Shrug: 1 }), nod: 26, lean: 18, hipsY: -0.13, ...wide(0.04) },
  cheer: { ...both({ Raise: 12, Out: 148, Elbow: 16, Hand: 'fist' }), nod: -13, lean: -6, ...wide(0.09) },
  victory: { rRaise: 15, rOut: 155, rElbow: 8, rHand: 'fist', lIK: 1, lTo: 'hip', nod: -10, side: 4, ...wide(0.08) },
  grab: { ...both({ Raise: 82, Out: 10, Elbow: 28, Hand: 'grab' }), lean: 13, footRz: -0.18, footLz: 0.1 },
  brace: { ...both({ Raise: 60, Out: 22, Elbow: 55, Hand: 'open' }), lean: -7, hipsY: -0.08, footRz: -0.26, ...wide(0.07) },
  stride: { plantL: 0, plantR: 0, lThigh: 32, lKnee: 12, rThigh: -22, rKnee: 38, lRaise: -25, rRaise: 38, lElbow: 35, rElbow: 45, lean: 8 },
  jumpTuck: { plantL: 0, plantR: 0, lThigh: 62, lKnee: 105, rThigh: 8, rKnee: 78, lOut: 140, rOut: 112, lElbow: 20, rElbow: 45, lHand: 'fist', rHand: 'fist', nod: -12 },
  starJump: { plantL: 0, plantR: 0, lThighOut: 28, rThighOut: 28, lKnee: 14, rKnee: 14, lOut: 138, rOut: 138, lElbow: 4, rElbow: 4, lHand: 'open', rHand: 'open' },
  sit: { plantL: 0, plantR: 0, hipsY: -0.40, lThigh: 88, rThigh: 88, lKnee: 88, rKnee: 88, lThighOut: 5, rThighOut: 5, ...both({ Raise: 24, Elbow: 45 }), lean: 3 },
  kneel: { plantL: 0, plantR: 0, hipsY: -0.40, rThigh: 88, rKnee: 92, lThigh: -8, lKnee: 100, lean: 6, nod: 6 },
  lie: { plantL: 0, plantR: 0, roll: -90, ...both({ Out: 16, Raise: 0, Elbow: 6 }), lThighOut: 6, rThighOut: 6 },
};
export function poseByName(name) {
  const p = POSES[name];
  if (!p) throw new Error(`Unknown pose "${name}". Valid: ${Object.keys(POSES).join(', ')}`);
  return { ...POSE_NEUTRAL, ...p };
}
````

# Chapter 15 - Cinematic Camera and Cinematography

**Chapter card**

```yaml
CONCEPT: "the camera is solved from what must be in the frame"
PURPOSE: "cinematic angles that never lose the subject"
INPUTS: "subject, size, azimuth, elevation, screen position, lens"
DECISION: "one clear move per shot, or none"
ALGORITHM: "find target -> compute distance from size and lens -> place -> ease"
ARCHITECTURE: "camera.js, called per frame from stage.js"
IMPLEMENTATION: "src/camera.js"
INTEGRATION: "shot.cam in film.js"
DO: "use layers and parallax in 2.5D"
DON'T: "add shake or drift without a reason"
DIAGNOSTICS: "check warns on out-of-frame, caption overlap and occlusion"
ACCEPTANCE: "subject readable in the first and last frame of every shot"
```

```yaml
MODULE_07:
  what_you_learn: camera language as numbers
  why: angle and movement carry meaning; random movement destroys it
  problem: hand-placed camera coordinates clip, miss the subject and drift
  decision: describe the shot by subject, frame height, azimuth, elevation and lens; the solver computes position
  procedure: [choose size, angle, lens, one movement, offset, check framing]
  code: src/camera.js (listed in 07.4)
  correct_result: subject framed as planned for the whole shot
  incorrect_result: cut-off head, blocked face, camera under floor
  detection: validator framing and occlusion checks; shots sheet
  repair: change az or sx for occlusion; sy or size for cut heads
  completion: [every move has a written reason]
```

## 15.1 Solver

```yaml
distance: "d = h / (2 * tan(vfov/2)),  vfov = 2*atan(35 / (2*lens))"
position: "target + d * (sin az * cos el, sin el, cos az * cos el)"
tracking: "`on: name` follows the character every frame"
spline: "movement is start -> `to` with an easing; chain two shots for a two-segment move"
floor: camera height is clamped to 0.12 m
```

## 15.2 Shot and movement library

| name | purpose | film.js | lens | ease | check | typical failure |
|---|---|---|---|---|---|---|
| establishing | where are we | size:'xwide', el:12 | 28-35 | inout | no world edge | character invisible |
| wide | body in place | size:'wide' | 35 | inout | feet in frame | dead space |
| medium | gesture + face | size:'medium' | 45 | inout | hands in frame | cut hands |
| close-up | emotion | size:'closeup' | 55-70 | out | eyes upper third | hair cut badly |
| extreme close-up | one detail | size:'ecu' | 70 | out | target exact | nose fills frame |
| low angle | power, threat, awe | el:-8..-15 | 30-40 | - | head not cut | looks up nostrils |
| high angle | weakness | el:20..40 | 45 | - | floor interesting | foreshortened blob |
| eye level | neutral | el:0..5 | 45-55 | - | - | dull if repeated |
| over the shoulder | relationship | on: other, az so that the near actor is at the edge, sx:0.2, dof:0.5 | 60 | - | face not blocked | back of head fills frame |
| profile | decision, tension | az:80..95 (3D) | 55 | - | nose room | flat in 2.5D |
| tracking | follow a walker | on:name during walkTo | 40 | inout | steady size | subject exits |
| dolly in (push-in) | rising importance | to:{size:'closeup'} | 45 | inout | no clipping | too fast |
| pull-back / reveal | new information | start close, to:{size:'wide'} | 35 | inout | reveal is visible | nothing to reveal |
| crane | scale, opening/closing | el: 30 -> 3 | 35 | inout | floor clamp | dizziness |
| orbit | show depth | az: -35 -> 5 | 50 | inout | occluders | flat cards in 2.5D |
| pan | connect two things | on:[x,y,z], to:{on:[x2,y2,z2]} | 40 | inout | both ends composed | motion without target |
| tilt | height | on point moves in y | 40 | inout | - | - |
| aerial / drone | geography | el:45..70, size:'xwide' | 28 | linear | set covers ground | empty plane |
| rack focus | shift attention | two shots, or animate dof and `on` | 60 | - | new subject sharp | unreadable blur |
| handheld | unease | hand:0.3..0.6 | any | - | captions stable | nausea |
| dutch | wrongness | roll:6..10 | 55 | - | used rarely | gimmick |

Rules: one movement per shot; moves under 20 degrees or one size step for shots under 2 s; ease in and out; never cut between two nearly identical framings.

Verified snippet (from the tested example):
```js
camera: { size: 'wide', on: [0, 1.0, 0], az: -18, el: 12, lens: 35, to: { az: -4, el: 3, size: 'full' } }
```

# Chapter 16 - Materials, Textures, Lighting, Shaders

**Chapter card**

```yaml
CONCEPT: "colour is material response times light, then one tone curve"
PURPOSE: "depth and mood without extra geometry"
INPUTS: "mode, time of day, palette"
DECISION: "toon materials for 2.5D, PBR for 3D"
ALGORITHM: "key, fill, rim -> shadows -> fog -> lens -> tone map"
ARCHITECTURE: "look.js owns renderer, materials, lights and lens"
IMPLEMENTATION: "src/look.js"
INTEGRATION: "film.js picks a light preset by name"
DO: "keep the face the clearest thing in frame"
DON'T: "apply tone mapping twice"
DIAGNOSTICS: "still of the darkest shot; look for grey faces and blown highlights"
ACCEPTANCE: "face readable in every shot"
```

```yaml
MODULE_08:
  what_you_learn: light and material choices that make shapes readable
  why: good geometry looks like plastic under bad light
  problem: flat lighting, clipped highlights, wrong colour space
  decision: one key, one rim, one fill, one environment; ACES tone mapping; colours authored in sRGB
  procedure: [pick preset, check face readability, add practicals, add effects last]
  code: look.js (listed in chapter 11), fx/light.js, fx/materials.js (chapter 17)
  correct_result: face readable, silhouette separated, shadows grounded
  incorrect_result: black faces, white patches, floating characters
  detection: thumbnail test at 270 px wide
  repair: see table below
  completion: [every light preset used was inspected]
```

## 16.1 Light presets

| preset | key | mood |
|---|---|---|
| day | warm white, high | neutral |
| golden | orange, low | warmth, victory |
| dusk | pink-orange with blue fill | change, discovery |
| night | cool blue, warm bounce | unease, quiet |
| indoor | warm lamp | home |
| studio | soft white | explanation |

## 16.2 Material values

| surface | roughness | metalness |
|---|---|---|
| skin | 0.6-0.7 | 0 |
| cloth | 0.85 | 0 |
| painted wood | 0.6 | 0 |
| plastic | 0.35 | 0 |
| metal | 0.2-0.45 | 1 |

## 16.3 Colour-space rules

Colour textures: `colorSpace = SRGBColorSpace`. Data textures (normal, roughness, height): leave linear. Custom shaders that draw to screen: tone map and convert to sRGB exactly once. Post chains end with OutputPass.

| symptom | cause | repair |
|---|---|---|
| washed out | sRGB applied twice | remove one conversion |
| very dark effect pass | missing sRGB conversion | add `toSRGB` or OutputPass |
| white blown faces | exposure or key too high | lower preset exposure |
| flat faces | key on camera axis | move key 35-50 degrees |
| character merges with set | same value and hue | rim light, different jacket colour, dof |

Performance: every extra light costs every pixel. Keep at most 3 extra point lights per set.

# Chapter 17 - Complete 72-Technique Implementation Library

```yaml
how_to_read: "find the technique in the coverage table, then open only its entry (search for its number)"
proof: "each demo was rendered without and with the technique; it passed only if the picture changed or a numeric check held"
timing_warning: "single-sample timings from a 2-core machine; small differences are noise"
```

## 17.1 Coverage table

| Technique | Category | Visual purpose | Implementation method | API/math | Prerequisites | Where to use | When to avoid | Cost | Fallback | Validation |
|---|---|---|---|---|---|---|---|---|---|---|
| T01 Hydraulic Erosion | Terrain | valleys, gullies and fans that make ground look carved by water | droplet simulation on a height array, done once before rendering | hydraulicErosion(h,n,opts); Float32Array; bilinear gradient | square height grid n*n (n>=64), seed | mountains, canyons, hero landscapes seen from above | flat interiors, cities, anything where ground is under 10% of frame | low | thermalErosion (T65) or ridged fbm noise | all heights finite; total mass ratio close to 1; side-by-side still shows channels. |
| T02 Geometry Clipmaps | Terrain | huge ground with detail near the camera and few triangles far away | nested grid rings, cell size doubling per ring, centre snapped to the coarse grid | clipmap(heightAt, center, {levels,cells,cell}); BufferGeometry | a height FUNCTION heightAt(x,z), camera position | flights, long roads, wide landscapes with a moving camera | rooms, small stages, fixed close cameras (one plane is simpler) | low | one heightMesh with segStep, plus fog | render a slow dolly contact sheet and look for cracks and wobble. |
| T03 Texture Splatting | Terrain | sand, grass and rock blending by height and slope on one mesh | shader patch that mixes 3 tiling textures with computed weights | splatMaterial(layers); onBeforeCompile; world position and world normal | 3 seamless textures, terrain with normals | any natural ground larger than a few metres | stylised flat-colour looks; small props | medium | vertex colours by height (heightMesh colorFn) | still from the widest camera shows all three layers and no grid pattern. |
| T04 Rayleigh Scattering | Atmosphere | believable sky that goes blue overhead and orange at sunset | analytic single-scattering shader on an inside-facing dome | skyMaterial/skyDome; wavelength coefficients; phase functions | sun direction vector | outdoor shots that show sky, sunrise and sunset beats | interiors; flat-design 2.5D where a two-colour gradient is the style | medium | gradient sky dome (already in look.js) | still with low sun is orange near the horizon and blue above. |
| T05 Image-Based Lighting | Lighting | soft coloured light and reflections from all directions | pre-filtered environment map rendered from a tiny room scene | PMREMGenerator.fromScene(new RoomEnvironment(),0.04); scene.environment; environmentIntensity | a WebGLRenderer, PBR (Standard/Physical) materials | every 3D shot with PBR materials, required for metals | toon 2.5D (MeshToonMaterial ignores it) | high | hemisphere light plus fill light | metal test sphere shows a readable reflection. |
| T06 Crepuscular Rays | Atmosphere | shafts of sunlight breaking through gaps | screen-space radial smear of unblocked sky pixels toward the sun | GODRAY_FRAG with post(); depth texture | scene rendered to an HDR target with depth, sun position projected to screen UV | windows, trees, clouds, ruins with the sun in or near frame | sun behind the camera (effect is invalid); every shot | low | volumetric cone cards (T40) | on/off stills: shafts start at the sun and are cut by occluders. |
| T07 Wingtip Vortices | Aero effects | shows lift and speed behind wings | spiral line strands behind each wing tip, fading with age | wingtipVortices(); Line, vertex colours, additive blending | wing tip positions, aircraft forward axis | banking jets, race cars with aerofoils, dramatic fly-pasts | stationary or slow objects | low | two thin fading tubes | spiral starts exactly at both tips and fades to nothing. |
| T08 Shock Diamonds | Aero effects | supersonic exhaust with bright repeating cells | additive shader on a pinched open cylinder | shockDiamonds(); ShaderMaterial; CylinderGeometry | nozzle position and direction | rocket or afterburner close-ups | car exhaust, candles, any subsonic flame | low | emitter (T69) with orange sprites | still shows at least 4 distinct bright cells fading downstream. |
| T09 Vapor Cone | Aero effects | white condensation cone at transonic speed | noisy translucent conical shell whose strength depends on a mach value | vaporCone(); update(t,mach) | flight axis, a mach timeline | the single "breaking the sound barrier" beat | low speed, repeated use, dry space scenes | low | expanding ring plus camera shake and flash | visible only for mach 0.86..1.10. |
| T10 Wave Function Collapse | Procedural | non-repeating but consistent layouts (streets, pipes, floor tiles) | tiled-model wave function collapse on a grid with restarts | wfc(tiles,w,h,seed) | tiles with 4 edge labels and weights, seed | city road grids, dungeon or panel layouts built once | hero compositions that need exact placement | low | hand-written grid array | zero mismatched edges; same seed gives the same grid. |
| T11 Interior Mapping | Materials | rooms with depth behind flat windows | ray against imaginary room planes inside the fragment shader | interiorMaterial({rooms,depth}); ShaderMaterial | flat facade plane with 0..1 UVs | city buildings at medium and far distance | a window the camera enters or a character stands behind | low | emissive window map (T24) | two camera angles show different side walls. |
| T12 Quaternion Rotation | Animation | rotations that never flip or wobble | quaternions from axis-angle, multiplied to combine, slerped to blend | orient(q0,q1,u); quatAim(from,to); Quaternion.slerp/setFromAxisAngle | unit quaternions | every joint, camera orientation blend, object tumbling | storing authoring values as quaternions (author in degrees, convert once) | low | a single-axis angle | half-way rotation equals half the angle and stays unit length. |
| T13 Strata Noise | Terrain | layered rock bands that read as geology | height-indexed palette with noise bending the layer lines | strataColor(out,x,y,z); vertex colours | terrain or cliff with enough vertices | canyons, cliffs, cut-away ground | grass fields, snow | low | horizontal stripes without noise | bands continuous around the landform. |
| T14 Boolean Cuts | Geometry | real windows, doors and openings | 2D shape with holes, extruded (exact and watertight) | wallWithHoles(w,h,depth,holes); THREE.Shape, Path, ExtrudeGeometry | hole rectangles or ellipses fully inside the outline | walls, panels, plates, signs | arbitrary 3D subtraction (no CSG library here) | low | build the wall from 4 boxes around the opening | object behind is visible through the hole from the camera. |
| T15 Moonlight | Atmosphere | night that stays readable | dim blue key high up, dark warm bounce, moon disc with halo | moonlight(scene,dir); DirectionalLight, HemisphereLight | scene without day lights | night exteriors | interiors lit by lamps (use lamps as key instead) | low | the `night` light preset | eyes and mouth readable in a 270px thumbnail. |
| T16 GPU Instancing | Performance | thousands of repeated objects at one draw call | InstancedMesh with per-instance matrix and colour | instanced(geo,mat,count,place); setMatrixAt, setColorAt | one geometry and one material for all copies | grass, windows, bolts, crowds of identical props | fewer than about 20 copies; objects with different geometry | low | merge geometries once | renderer.info.render.calls stays under 10 for the group. |
| T17 Blackbody Color | Lighting | physically plausible lamp, fire and sky colours | Kelvin to RGB curve fit | blackbody(kelvin) | temperature 1000-40000 | every practical light, flames, hot metal | fantasy or neon colours | low | fixed hex palette | 1800 K is red>blue, 12000 K is blue>red. |
| T18 Inverse Square Falloff | Lighting | pools of light that fade naturally with distance | point light with decay 2 and intensity in candela | lamp(position,{candela,range}); PointLight(color,intensity,distance,2) | scene units in metres | lamps, candles, screens | the sun (use directional) | low | baked radial gradient card | irradiance(I,1)/irradiance(I,2) = 4. |
| T19 Flicker Noise | Lighting | living flames and faulty bulbs | pure function of time from hashed noise and two sines | flicker(t,seed,depth) | render time t | fire, candles, neon failure, horror beats | key light on a face for long shots (tiring) | low | constant intensity | same t returns the same value. |
| T20 Heat Haze | Atmosphere | shimmering hot air | final-image UV offset from scrolling noise inside a mask | HAZE_FRAG with post(); uniforms t, amount, top | HDR render target | desert, engines, fire foreground | faces and captions inside the mask | low | none needed; drop it | difference confined to the masked band. |
| T21 Eye Adaptation | Post | eyes adjusting when moving between dark and light | exposure curve pre-computed over the whole film with a time constant | adaptationCurve(luminanceAt,duration) | a luminance value per time (authored per shot) | tunnel exit, lights switched on | ordinary cuts (viewers read it as a mistake) | low | keyframe exposure directly | values rise monotonically after a dark step. |
| T22 High-Poly Models | Geometry | smooth silhouettes where the viewer can see them | segment count from projected size | segmentsFor(radius,distance,vfov,screenH) | camera distance and field of view | heads, wheels, domes in close shots | tiny or distant objects | low | flatShading with a low-poly style choice | near object asks for more segments than the far one. |
| T23 PBR Textures | Materials | surfaces that respond to light like real material | matched albedo, normal and roughness maps from one pattern function | pbrBrickMaterial(); MeshStandardMaterial map/normalMap/roughnessMap | UVs, lights, preferably an environment | walls, floors, hero props | toon 2.5D | medium | flat colour with good geometry | side light shows mortar recessed. |
| T24 Emissive Maps | Materials | lit windows, screens and signs | emissive map that is black except where light comes out | windowMaterial(); emissive, emissiveMap, emissiveIntensity | UVs | night cities, devices, magic runes | using it to brighten a dark scene | low | small unlit quads | windows stay bright with all lights off. |
| T25 Soft Shadows | Lighting | shadow edges without stair steps | filtered shadow map with radius, version-aware | softShadows(renderer,light,radius); PCFShadowMap / VSMShadowMap | shadows already enabled (T46) | sun and key shadows in close and medium shots | hard noon or horror looks that want crisp shadows | high | contact blob texture under feet | count of changed edge pixels above 500 in test. |
| T26 Planar Reflection | Materials | mirror floors and calm water | second render from a mirrored camera, projected onto the floor | planarReflection(renderer,scene,camera,floor,w,h) | flat reflector at y=0, render target | wet stage, polished hall, lake | uneven or rough ground; no GPU budget (doubles render) | low | flipped copies of objects under a translucent floor | reflected base meets real base. |
| T27 Roughness Map | Materials | wet and dry patches on one surface | grayscale roughness texture | roughnessMap(); material.roughnessMap (green channel), roughness=1 | UVs, a light in reflective position | rain streets, worn metal, polished paths | toon mode | low | separate glossy puddle meshes | highlight appears only in wet patches. |
| T28 Atmospheric Fog | Atmosphere | mist hugging the ground | analytic height-fog integral patched into standard materials | heightFog(material,{density,falloff}); onBeforeCompile | materials created by the set | valleys, graveyards, mornings, depth separation | interiors; combining with heavy exponential fog | low | scene.fog | tops of pillars clearer than bases. |
| T29 GPU Particles | Particles | rain, snow, dust with tens of thousands of points | positions computed in the vertex shader from seed and t | gpuParticles(); Points, ShaderMaterial | box volume, time uniform | weather and ambient dust | particles that must collide or be individually directed | medium | emitter (T69) with a few hundred sprites | same t gives identical image. |
| T30 Bloom | Post | glow around bright sources | threshold, blur mips, add, then tone map | bloomComposer(); EffectComposer, RenderPass, UnrealBloomPass, OutputPass | HDR values above threshold | lamps, magic, screens at night | day scenes, faces, white clothes | low | additive halo sprites (T64) | only emissive objects gain a halo. |
| T31 ACES | Post | filmic highlight roll-off | ACES tone mapping operator | useACES(renderer,exposure); ACESFilmicToneMapping | lit HDR scene | default for every 3D film | flat poster looks that need exact hex colours | low | NeutralToneMapping | aces(10) <= 1 and increasing. |
| T32 Color Script | Art direction | colour that follows the story | named grade per beat (gain, lift, saturation) fixed before building | COLOR_SCRIPT, gradeUniforms(name), GRADE_FRAG | beat sheet | every film | more than 4 grades in a short | low | `grade:[colour,alpha]` soft-light tint in the shot | contact sheet reads as the planned colour sequence. |
| T33 Parallax Layers | 2.5D | depth from flat art when the camera moves | cards at different z, perspective camera translating | parallaxLayers(layers); ShapeGeometry | at least 3 depths, camera that translates | the backbone of 2.5D mode | azimuth changes beyond +-25 degrees (cards look thin) | low | scale layers at different rates | two camera x positions show different layer offsets. |
| T34 Atmospheric Perspective | 2.5D | distance read through colour | lerp layer colour toward sky by an exponential of distance | aerialTint(color,distance,sky,range) | sky colour | layered mountains, city silhouettes | interiors | low | scene.fog | each layer lighter than the one in front. |
| T35 Inverse Kinematics | Animation | hands and feet land exactly on targets | closed-form two-bone solve with a pole direction | twoBoneIK(root,target,l1,l2,pole); Performer.solve | bone lengths, target, pole | planted feet, hand on face or object | free gestures (FK reads better) | low | FK angles | end within 1 mm of target, lengths unchanged. |
| T36 Squash and Stretch | Animation | weight and impact in cartoon motion | scale one axis and compensate the other two | squash(object,s) | pivot at the contact point | jumps, bouncing props, surprise pops | realistic faces and rigid objects | low | none | scale product equals 1. |
| T37 Secondary Motion | Animation | things that lag and overshoot (hair, ears, antenna, camera settle) | damped spring simulated once in fixed steps then looked up | springFollow(driver,duration,{stiffness,damping}) | a pure driver function | anything hanging from a moving body | planted feet, contact points | low | per-channel time lag | overshoots then within 1% at the end. |
| T38 Procedural Wind | Animation | grass, leaves and cloth that breathe | vertex shader sway weighted by height | windMaterial(color,{amp,freq,height}); update(t) | geometry with its base at y=0 | vegetation, flags, hanging cloth | rigid structures | low | rotate whole plants by a sine | bases identical between two times, tips differ. |
| T39 Rim Lighting | Lighting | separates the character from the background | strong directional light from behind, placed relative to camera azimuth | rimLight(camAzimuth); look.js rig.apply(name,focus,camAz) | camera azimuth | every character shot | flat front-lit comedy looks | low | inverted-hull outline | thumbnail silhouette reads against the set. |
| T40 Volumetric Light | Atmosphere | visible light beam in dusty air | ray-march inside a cone, additive | lightBeam({apex,angle,length}); ShaderMaterial BackSide | cone apex and angle matching a spotlight | stage spot, street lamp at night, window shaft | bright daylight | medium | translucent gradient cone | beam brightest near apex, floor not penetrated. |
| T41 Particle Systems | Particles | one believable effect made of several behaviours | compose emitters (flame, ember, smoke) with shared origin | campfire(origin); emitter() | emitter (T69) | fire, explosions, engine wash | adding layers that are not visible in the framing | medium | two emitters | each layer identifiable in a still. |
| T42 Hit Stop | Animation | impacts that feel heavy | remap action time to hold for a few frames at a hit | hitStop(t,hits,hold) | list of impact times | punch, crash, landing | camera and narration time (never freeze the audio clock) | low | camera shake | value constant for exactly `hold` seconds. |
| T43 Normal Map | Materials | surface bumps without extra triangles | tangent-space normal texture from a height function | normalMap(heightAt,size,strength); material.normalMap | UVs, a light at an angle | bricks, fabric, skin grain, plates | large relief seen on the silhouette (use displacement) | low | bumpMap or real geometry | relief visible only when the light is angled. |
| T44 Ambient Occlusion | Post | contact darkening in creases and under objects | screen-space sampling of depth with reconstructed normal | SSAO_FRAG with post(); tanHalf = tan(fov/2) | depth texture | furniture, walls meeting floors, mechanical detail | faces in close-up, no-GPU draft renders | medium | painted contact blobs | flat open floor unchanged, junctions darker. |
| T45 Directional Light | Lighting | sunlight and main key direction | DirectionalLight placed from azimuth and elevation | sunLight(az,el,color,intensity) | none | key light of every outdoor shot | relying on it alone (add hemisphere fill) | low | hemisphere only (flat) | one side of the face slightly darker. |
| T46 Shadows | Lighting | grounding objects to the floor | shadow mapping with a tight orthographic box | enableShadows(renderer,scene,light,{box,mapSize}) | renderer.shadowMap.enabled, castShadow, receiveShadow | all 3D shots | 2.5D cards with painted shadows | medium | blob texture | feet have touching shadows. |
| T47 HDRI Skybox | Atmosphere | sky as both background and light source | float equirectangular texture with sun above 1, pre-filtered | hdriSky(renderer,{sun}); EquirectangularReflectionMapping | float texture support (WebGL2) | reflective objects outdoors | toon mode | medium | room environment plus gradient dome | chrome sphere shows sun and horizon. |
| T48 Exponential Fog | Atmosphere | cheap depth and mystery | squared exponential fog | expFog(scene,color,density); FogExp2 | background colour equal to fog colour | forests, night streets, hiding set ends | hiding bad geometry (forbidden) | low | linear Fog | subject distance keeps f below 0.1. |
| T49 LOD | Performance | fewer triangles for far objects | THREE.LOD with three detail levels and hysteresis | makeLOD(material,radius); lod.addLevel | 2-3 versions of an asset | many copies across large depth | hero characters, static framing (just build the right detail) | low | one mid-detail mesh | triangle count drops more than 40% in the test. |
| T50 Frustum Culling | Performance | no time spent on objects outside the frame | bounding-sphere versus camera frustum (automatic) | mesh.frustumCulled; visibleCount(camera,meshes) | correct bounding spheres | keep enabled everywhere | disable only for shader-moved geometry | low | hide whole groups per shot | draw calls more than halved in test. |
| T51 Tone Mapping | Post | mapping HDR light to screen consistently | one chosen operator and exposure per film | setToneMapping(renderer,name,exposure) | decision in the visual bible | always | switching operators between shots | low | none | unknown names throw. |
| T52 Albedo | Materials | the true colour of a surface | colour texture without painted light | albedoMap(); material.map with SRGBColorSpace | UVs | all textured surfaces | baking shadows into it | low | material.color | under flat light it looks like paint swatches. |
| T53 Diffuse | Materials | matte surfaces | Lambert shading | diffuseMaterial(color); lambert(n,l) | normals | cheap distant objects, cloth, paper style | wet, metal or glossy things | low | MeshStandardMaterial roughness 1 | cos 60 degrees gives 0.5. |
| T54 Roughness | Materials | control of highlight sharpness | roughness value per material | roughnessMaterial(color,r) | lights or environment | every PBR material: skin 0.6, cloth 0.85, plastic 0.35, glass 0.05 | roughness 0 (flickering pinpoint) | low | Lambert | highlight size grows with the value. |
| T55 Metallic | Materials | gold, steel, chrome | metalness 1 with environment | metalMaterial(color,roughness) | scene.environment (mandatory) | real metals only | values between 0 and 1; scenes without environment | low | glossy dielectric with warm colour | reflection visible and tinted. |
| T56 UV Mapping | Geometry | textures at equal size without stretching | box projection UVs from position and dominant normal | boxUV(geometry,scale) | non-indexed geometry | boxes, walls, extrusions | organic shapes (use loft UVs) | low | solid colour | brick size equal on two faces. |
| T57 Screen Space Reflections | Post | reflections on wet floors from what is on screen | ray-march reflected ray through the depth buffer | SSR_FRAG; proj, invProj, view, camWorld uniforms | colour and depth targets, floor at y=0 | wet street with visible objects above | objects off screen or hidden (cannot be reflected) | medium | planar reflection (T26) | reflection aligned under objects. |
| T58 Motion Blur | Post | natural smear on fast movement | average several renders across the shutter interval | motionBlur(renderer,drawAt,w,h,t,{samples,shutter}) | a PURE drawAt(t) | whip pans, punches, fast vehicles | whole film (cost = samples x), readable text | high | stretch the object along velocity | mean brightness unchanged within 3 levels. |
| T59 Depth of Field | Camera | directs the eye to the subject | blur radius from distance to focus plane | DOF_FRAG; look.js makeLens (camera.dof in a film) | depth texture | close-ups and over-the-shoulder | wide establishing shots; every shot (doubles cost) | low | fog or darker background | eyes sharp, background soft. |
| T60 Procedural Noise | Procedural | natural variation for any parameter | seeded value noise summed in octaves | noise2(x,y,seed); fbm(x,y,octaves,seed) | seed | terrain, wear, handheld camera, idle motion | hiding weak geometry | low | two sines | same input gives same output. |
| T61 Parallax Mapping | Materials | deep-looking relief on a flat face | march the view ray through a height texture | parallaxMaterial(map,heightTex,depth) | plane with UVs, camera at an angle | walls and floors seen obliquely | silhouettes, curved meshes, very grazing views | low | normal map | bricks occlude mortar differently from two angles. |
| T62 Ray Tracing | Rendering | exact reflections and shadows for a hero still | analytic sphere and plane tracing in a fragment shader | RAYTRACE_FRAG; quad() | scene described by maths, not meshes | an orb, marbles, a logo moment | characters and sets (no triangle tracer here) | low | environment map reflections | mirror sphere shows the other spheres. |
| T63 Global Illumination | Lighting | coloured bounce light | one weak coloured point light per large bright surface | bounceLights(scene,surfaces) | knowledge of the big surfaces | red carpet, green wall, orange sand | claiming true global illumination; many lights (cost) | low | hemisphere ground colour | nearby object takes the surface colour. |
| T64 Mie Scattering | Atmosphere | haze glow around sun and lamps | camera-facing card shaped by Henyey-Greenstein | miePhase(cos,g); mieHalo(pos,color,size,g,gain) | light position | night lamps, hazy sun | clear dry daylight interiors | low | additive sprite | forward > side > back. |
| T65 Thermal Erosion | Terrain | scree slopes and softened cliffs | move material from over-steep cells to lower neighbours | thermalErosion(h,n,{iterations,talus,rate}) | height grid | after or instead of hydraulic erosion | sharp stylised peaks | low | blur the height array | excess steepness decreases and mass is conserved. |
| T66 Subdivision Surface | Geometry | smooth organic shapes from a coarse cage | Loop subdivision of a welded triangle mesh | loopSubdivide(geometry) | closed manifold triangle mesh | props, rocks, soft furniture | hard-edged objects, skinned meshes (weights are lost) | low | loft with more segments | 12 triangles become 48. |
| T67 Displacement Mapping | Geometry | real relief that changes the outline | move vertices along normals by a height function | displace(geometry,heightFn,strength) | dense mesh, smooth normals | rocks, planets, bark | thin parts; coarse meshes | low | normal map | silhouette differs from the sphere. |
| T68 Tessellation | Geometry | add vertices where deformation or displacement needs them | CPU midpoint split (WebGL2 has no tessellation stage) | tessellate(geometry,times) | triangle mesh | before displacement or bending | times > 4 (4^times growth) | medium | build with more segments | 12 triangles become 192 after two passes. |
| T69 Particle System | Particles | sparks, puffs, bubbles | one emitter whose state is a pure function of seed, index and t | emitter({count,life,velocity,spread,gravity,start,stop}) | origin and time | any small burst or stream | more than about 1000 sprites (use T29) | low | a few animated cards | rendering t=0.4 then t=2 equals rendering t=2 directly. |
| T70 Fluid Simulation | Particles | curling smoke or ink on a 2D plane | grid stable-fluids with advection and pressure projection | fluid2D(n).step(); fluidTexture(sim) | fixed time step, bake before reading | a smoke card, ink transition | 3D volume, large n (cost n^2 x iterations) | low | particle smoke | density finite and rising. |
| T71 Rigid Body Dynamics | Physics | believable falling and colliding objects | fixed-step simulation recorded once, looked up by time | simulateSpheres(bodies,{duration}) | initial positions and radii | balls, rubble approximated by spheres | complex shapes or stacks that must be exact (animate by keys) | low | keyframed arcs with bounce ease | overlap below 0.06 m, none under floor. |
| T72 Collision Mesh | Physics | keep things from passing through characters and furniture | push points out of capsules and boxes | pushOutOfCapsule(p,a,b,r); pushOutOfBox(p,box,r) | proxy shapes per object | camera, props, particles, hand targets | testing against render triangles | low | increase distance by hand | pushed point lies exactly on the surface. |

## 17.2 Entries

### T01 Hydraulic Erosion

```yaml
meaning: "Simulate thousands of raindrops that pick soil up on steep fast stretches and drop it where they slow down."
category: "Terrain"
purpose: "valleys, gullies and fans that make ground look carved by water"
data_prerequisites: "square height grid n*n (n>=64), seed"
math: "direction = old*inertia - gradient*(1-inertia); capacity = max(-dh*speed*water*k, minimum); dig at most -dh so no new pit is made."
algorithm: "1 spawn drop at seeded point. 2 read height and gradient bilinearly. 3 step one cell downhill. 4 dig or deposit by capacity. 5 spread the change over the 4 corner samples. 6 update speed and water; stop at edge or after `life` steps."
apis_shaders: "hydraulicErosion(h,n,opts); Float32Array; bilinear gradient"
integration: "makeHeights -> hydraulicErosion -> heightMesh. Run once at set build time, never per frame."
best_use: "mountains, canyons, hero landscapes seen from above"
avoid: "flat interiors, cities, anything where ground is under 10% of frame"
performance_cost: "low; demo frame 110 ms off, 73 ms on (540x960, CPU rendering, one sample)"
failure_modes: "spikes or holes (erode too high); no visible change (too few drops); NaN heights."
detection: "h.every(Number.isFinite) is false; before/after stills look identical."
repair: "lower erode to 0.3 or less; raise drops to about 2 per cell; clamp drop start inside n-2."
validation: "all heights finite; total mass ratio close to 1; side-by-side still shows channels."
fallback: "thermalErosion (T65) or ridged fbm noise"
test_result: "passed; picture difference 8.26; finite=true mass 0.911"
```

Code (part of `src/fx/terrain.js`):

<!-- file: src/fx/terrain.js part 4/21 -->
````js
// #region T01
/** Droplet hydraulic erosion (in place). Water runs downhill, picks up soil where fast, drops it where slow. */
export function hydraulicErosion(h, n, { drops = 12000, life = 30, inertia = 0.05, capacity = 4, erode = 0.3, deposit = 0.3, evaporate = 0.02, gravity = 4, seed = 7 } = {}) {
  const R = rand(seed);
  for (let d = 0; d < drops; d++) {
    let x = R() * (n - 2), y = R() * (n - 2), dx = 0, dy = 0, speed = 1, water = 1, soil = 0;
    for (let s = 0; s < life; s++) {
      const i = x | 0, j = y | 0, u = x - i, v = y - j, k = j * n + i;
      const a = h[k], b = h[k + 1], c = h[k + n], e = h[k + n + 1];
      const gx = (b - a) * (1 - v) + (e - c) * v, gy = (c - a) * (1 - u) + (e - b) * u;
      const old = a * (1 - u) * (1 - v) + b * u * (1 - v) + c * (1 - u) * v + e * u * v;
      dx = dx * inertia - gx * (1 - inertia); dy = dy * inertia - gy * (1 - inertia);
      const len = Math.hypot(dx, dy); if (len < 1e-8) break;
      dx /= len; dy /= len; x += dx; y += dy;
      if (x < 0 || y < 0 || x >= n - 1 || y >= n - 1) break;
      const i2 = x | 0, j2 = y | 0, u2 = x - i2, v2 = y - j2, k2 = j2 * n + i2;
      const now = h[k2] * (1 - u2) * (1 - v2) + h[k2 + 1] * u2 * (1 - v2) + h[k2 + n] * (1 - u2) * v2 + h[k2 + n + 1] * u2 * v2;
      const dh = now - old, room = Math.max(-dh * speed * water * capacity, 0.01);
      let amount; // positive = put soil down, negative = dig
      if (soil > room || dh > 0) amount = dh > 0 ? Math.min(dh, soil) : (soil - room) * deposit;
      else amount = -Math.min((room - soil) * erode, -dh);
      h[k] += amount * (1 - u) * (1 - v); h[k + 1] += amount * u * (1 - v); h[k + n] += amount * (1 - u) * v; h[k + n + 1] += amount * u * v;
      soil -= amount; speed = Math.sqrt(Math.max(0, speed * speed - dh * gravity)); water *= 1 - evaporate;
    }
  }
  return h;
}
// #endregion
````

### T02 Geometry Clipmaps

```yaml
meaning: "Several square rings of grid around the camera; each ring is twice as coarse as the one inside it."
category: "Terrain"
purpose: "huge ground with detail near the camera and few triangles far away"
data_prerequisites: "a height FUNCTION heightAt(x,z), camera position"
math: "ring L cell = c*2^L; centre = round(cam/(2*cell))*(2*cell); edge odd vertex height = average of neighbours."
algorithm: "1 for each level build a (cells+1)^2 grid. 2 skip the middle quarter for L>0. 3 average odd edge vertices to remove cracks. 4 compute normals. 5 rebuild only when the snapped centre changes."
apis_shaders: "clipmap(heightAt, center, {levels,cells,cell}); BufferGeometry"
integration: "rebuild in the set update() when the camera crosses a snap cell; positions depend only on camera position (pure)."
best_use: "flights, long roads, wide landscapes with a moving camera"
avoid: "rooms, small stages, fixed close cameras (one plane is simpler)"
performance_cost: "low; demo frame 24 ms off, 43 ms on (540x960, CPU rendering, one sample)"
failure_modes: "cracks between rings; terrain \"swimming\" while moving."
detection: "thin bright lines at ring borders; silhouettes that wobble during a dolly."
repair: "keep the edge averaging; snap the centre to twice the cell size."
validation: "render a slow dolly contact sheet and look for cracks and wobble."
fallback: "one heightMesh with segStep, plus fog"
test_result: "passed; picture difference 49.73"
```

Code (part of `src/fx/terrain.js`):

<!-- file: src/fx/terrain.js part 12/21 -->
````js
// #region T02
/** Geometry clipmap (simplified): nested rings of grid, cell size doubling outward, centred on the camera. */
export function clipmap(heightAt, center, { levels = 4, cells = 32, cell = 0.08, color = 0x86794f } = {}) {
  const group = new THREE.Group(), mat = new THREE.MeshStandardMaterial({ color, roughness: 0.95, flatShading: true });
  for (let L = 0; L < levels; L++) {
    const step = cell * 2 ** L, half = cells / 2;
    const cx = Math.round(center.x / (step * 2)) * step * 2, cz = Math.round(center.z / (step * 2)) * step * 2; // snap: no swimming
    const pos = [], idx = [];
    for (let j = 0; j <= cells; j++) for (let i = 0; i <= cells; i++) {
      const x = cx + (i - half) * step, z = cz + (j - half) * step;
      let y = heightAt(x, z);
      // stitch the outer edge to the coarser level: odd vertices become the average of their neighbours
      if ((i === 0 || i === cells) && j % 2) y = (heightAt(x, z - step) + heightAt(x, z + step)) / 2;
      if ((j === 0 || j === cells) && i % 2) y = (heightAt(x - step, z) + heightAt(x + step, z)) / 2;
      pos.push(x, y, z);
    }
    const inner = cells / 4;
    for (let j = 0; j < cells; j++) for (let i = 0; i < cells; i++) {
      if (L > 0 && i >= inner && i < cells - inner && j >= inner && j < cells - inner) continue; // hole = finer level
      const a = j * (cells + 1) + i, b = a + 1, c = a + cells + 1, d = c + 1;
      idx.push(a, c, b, b, c, d);
    }
    const g = new THREE.BufferGeometry();
    g.setAttribute('position', new THREE.Float32BufferAttribute(pos, 3)); g.setIndex(idx); g.computeVertexNormals();
    group.add(new THREE.Mesh(g, mat));
  }
  return group;
}
// #endregion
````

### T03 Texture Splatting

```yaml
meaning: "Each pixel takes a weighted mix of several ground textures."
category: "Terrain"
purpose: "sand, grass and rock blending by height and slope on one mesh"
data_prerequisites: "3 seamless textures, terrain with normals"
math: "rock = smoothstep(0.82,0.62,normal.y); grass = smoothstep(0.35,0.55,y)*(1-rock); sand = 1-rock-grass."
algorithm: "1 pass world position and normal to the fragment shader. 2 compute weights that sum to 1. 3 sample textures with world xz. 4 replace diffuseColor."
apis_shaders: "splatMaterial(layers); onBeforeCompile; world position and world normal"
integration: "terrain.material = splatMaterial([sand,grass,rock])."
best_use: "any natural ground larger than a few metres"
avoid: "stylised flat-colour looks; small props"
performance_cost: "medium; demo frame 58 ms off, 164 ms on (540x960, CPU rendering, one sample)"
failure_modes: "visible tiling; stretched texture on cliffs; dark result (textures not marked sRGB)."
detection: "repeated blobs in wide shots; streaks on vertical faces."
repair: "larger textures or a second noise-scaled sample; use xy/zy coordinates on steep faces; set colorSpace = SRGBColorSpace."
validation: "still from the widest camera shows all three layers and no grid pattern."
fallback: "vertex colours by height (heightMesh colorFn)"
test_result: "passed; picture difference 22.57"
```

Code (part of `src/fx/terrain.js`):

<!-- file: src/fx/terrain.js part 10/21 -->
````js
// #region T03
/** Texture splatting: blend N tiling textures with weights from height and slope. One draw call. */
export function splatMaterial(layers) {
  const m = new THREE.MeshStandardMaterial({ roughness: 0.95 });
  m.onBeforeCompile = (s) => {
    s.uniforms.tSand = { value: layers[0] }; s.uniforms.tGrass = { value: layers[1] }; s.uniforms.tRock = { value: layers[2] };
    s.vertexShader = 'varying vec3 vWorld; varying vec3 vWN;\n' + s.vertexShader.replace('#include <begin_vertex>',
      '#include <begin_vertex>\nvWorld = (modelMatrix * vec4(transformed,1.0)).xyz; vWN = normalize(mat3(modelMatrix) * objectNormal);');
    s.fragmentShader = 'uniform sampler2D tSand, tGrass, tRock; varying vec3 vWorld; varying vec3 vWN;\n' + s.fragmentShader.replace('#include <map_fragment>', `
      vec2 uvw = vWorld.xz * 0.9;
      float rock = smoothstep(0.82, 0.62, vWN.y);                 // steep = rock
      float grass = smoothstep(0.35, 0.55, vWorld.y) * (1.0 - rock); // higher = grass
      float sand = max(0.0, 1.0 - rock - grass);
      diffuseColor.rgb = texture2D(tSand, uvw).rgb*sand + texture2D(tGrass, uvw).rgb*grass + texture2D(tRock, uvw).rgb*rock;`);
  };
  return m;
}
// #endregion
````

### T04 Rayleigh Scattering

```yaml
meaning: "Short (blue) wavelengths scatter far more than long ones, so the sky colour depends on how much air light crosses."
category: "Atmosphere"
purpose: "believable sky that goes blue overhead and orange at sunset"
data_prerequisites: "sun direction vector"
math: "betaR = (5.8,13.5,33.1)e-3; phaseR = 3/(16pi)(1+mu^2); air path ~ 1/(elevation+0.12); transmittance = exp(-beta*path)."
algorithm: "1 view direction. 2 attenuate sunlight by the sun path. 3 add Rayleigh and Mie in-scatter along the view path. 4 ACES + sRGB."
apis_shaders: "skyMaterial/skyDome; wavelength coefficients; phase functions"
integration: "add skyDome({sunDir}) and point the key light the same way as sunDir."
best_use: "outdoor shots that show sky, sunrise and sunset beats"
avoid: "interiors; flat-design 2.5D where a two-colour gradient is the style"
performance_cost: "medium; demo frame 34 ms off, 91 ms on (540x960, CPU rendering, one sample)"
failure_modes: "white blown sky; sun direction of sky and light disagree."
detection: "highlights clipped above horizon; shadows falling toward the visible sun."
repair: "lower the 10.0 multiplier; use one sunDir constant for both."
validation: "still with low sun is orange near the horizon and blue above."
fallback: "gradient sky dome (already in look.js)"
test_result: "passed; picture difference 33.87"
```

Code (part of `src/fx/atmosphere.js`):

<!-- file: src/fx/atmosphere.js part 2/21 -->
````js
// #region T04
/** Sky dome with Rayleigh (blue scattering, ~1/wavelength^4) and Mie (white haze around the sun). */
export function skyMaterial({ sunDir = new THREE.Vector3(0.2, 0.15, -1), rayleigh = 1, mie = 1, g = 0.76 } = {}) {
  return new THREE.ShaderMaterial({
    side: THREE.BackSide, depthWrite: false,
    uniforms: { sunDir: { value: sunDir.clone().normalize() }, kR: { value: rayleigh }, kM: { value: mie }, g: { value: g } },
    vertexShader: 'varying vec3 vDir; void main(){ vDir = normalize(position); gl_Position = projectionMatrix * modelViewMatrix * vec4(position,1.0); }',
    fragmentShader: `varying vec3 vDir; uniform vec3 sunDir; uniform float kR, kM, g;
      ${TO_SCREEN}
      void main(){
        vec3 d = normalize(vDir); float mu = dot(d, sunDir);
        vec3 betaR = vec3(5.8e-3, 13.5e-3, 33.1e-3) * kR; float betaM = 4.0e-3 * kM;
        float h = max(d.y, 0.0);
        float airView = 1.0 / (h + 0.12), airSun = 1.0 / (max(sunDir.y, 0.0) + 0.12);   // path length through air
        vec3 sunLight = exp(-(betaR + betaM) * airSun * 4.0);                           // low sun loses blue -> orange
        float phaseR = 0.0597 * (1.0 + mu * mu);
        float phaseM = 0.0796 * (1.0 - g*g) / pow(1.0 + g*g - 2.0*g*mu, 1.5);
        vec3 total = betaR * phaseR + vec3(betaM * phaseM);
        vec3 col = 10.0 * sunLight * total / (betaR + betaM + 1e-6) * (1.0 - exp(-(betaR + betaM) * airView * 6.0));
        gl_FragColor = vec4(toSRGB(aces(col)), 1.0);
      }`,
  });
}
export function skyDome(opts, radius = 90) { return new THREE.Mesh(new THREE.SphereGeometry(radius, 48, 24), skyMaterial(opts)); }
// #endregion
````

### T05 Image-Based Lighting

```yaml
meaning: "An image of the surroundings lights the objects."
category: "Lighting"
purpose: "soft coloured light and reflections from all directions"
data_prerequisites: "a WebGLRenderer, PBR (Standard/Physical) materials"
math: "irradiance = integral of environment radiance over the hemisphere; PMREM stores it pre-blurred per roughness."
algorithm: "1 create PMREMGenerator. 2 bake once. 3 assign scene.environment. 4 dispose generator. 5 tune intensity 0.3-0.9."
apis_shaders: "PMREMGenerator.fromScene(new RoomEnvironment(),0.04); scene.environment; environmentIntensity"
integration: "look.js makeLightRig does this once per renderer; per-light-preset value `env` sets intensity."
best_use: "every 3D shot with PBR materials, required for metals"
avoid: "toon 2.5D (MeshToonMaterial ignores it)"
performance_cost: "high; demo frame 47 ms off, 481 ms on (540x960, CPU rendering, one sample)"
failure_modes: "everything flat and grey (too strong); metals black (no environment)."
detection: "shadows invisible; metal spheres near black."
repair: "lower environmentIntensity; assign the environment before the first frame."
validation: "metal test sphere shows a readable reflection."
fallback: "hemisphere light plus fill light"
test_result: "passed; picture difference 100.6"
```

Code (part of `src/fx/light.js`):

<!-- file: src/fx/light.js part 2/25 -->
````js
// #region T05
/** Image-based lighting: a small room is rendered into an environment map that then lights every PBR material. */
export function roomIBL(renderer, sc, intensity = 0.5) {
  const pm = new THREE.PMREMGenerator(renderer);
  sc.environment = pm.fromScene(new RoomEnvironment(), 0.04).texture;
  sc.environmentIntensity = intensity;
  pm.dispose();
}
// #endregion
````

### T06 Crepuscular Rays

```yaml
meaning: "Light rays appear because some of the sky is blocked and some is not."
category: "Atmosphere"
purpose: "shafts of sunlight breaking through gaps"
data_prerequisites: "scene rendered to an HDR target with depth, sun position projected to screen UV"
math: "48 samples from the pixel toward sun; weight decays 0.965 per step."
algorithm: "1 render scene. 2 mark far pixels as emitting. 3 accumulate toward the sun. 4 add, tone map."
apis_shaders: "GODRAY_FRAG with post(); depth texture"
integration: "project sun with vector.project(camera); pass uv = xy/2+0.5 each frame."
best_use: "windows, trees, clouds, ruins with the sun in or near frame"
avoid: "sun behind the camera (effect is invalid); every shot"
performance_cost: "low; demo frame 207 ms off, 177 ms on (540x960, CPU rendering, one sample)"
failure_modes: "smear from foreground; rays when the sun is off screen."
detection: "halos around characters; glow from a screen corner with no light source."
repair: "count only depth > half of far; fade strength to 0 when sun uv leaves 0..1 or z>1."
validation: "on/off stills: shafts start at the sun and are cut by occluders."
fallback: "volumetric cone cards (T40)"
test_result: "passed; picture difference 80.4"
```

Code (part of `src/fx/atmosphere.js`):

<!-- file: src/fx/atmosphere.js part 14/21 -->
````js
// #region T06
/** Crepuscular rays (screen space): smear the bright sky outward from the sun's screen position. */
export const GODRAY_FRAG = `
uniform sampler2D tColor; uniform vec2 sun; uniform float strength; ${'' }
${TO_SCREEN}
${LINEAR_DEPTH}
void main(){
  vec3 base = texture2D(tColor, vUv).rgb; vec3 sum = vec3(0.0); vec2 step = (vUv - sun) / 48.0 * 0.9; vec2 p = vUv; float w = 1.0;
  for (int i = 0; i < 48; i++) {
    p -= step;
    float isSky = smoothstep(far*0.5, far*0.6, viewZ(p));          // only unblocked sky emits light
    float nearSun = smoothstep(0.55, 0.0, distance(p, sun));
    sum += vec3(1.0, 0.82, 0.55) * isSky * nearSun * w; w *= 0.965;
  }
  gl_FragColor = vec4(toSRGB(aces(base + sum / 48.0 * strength)), 1.0);
}`;
// #endregion
````

### T07 Wingtip Vortices

```yaml
meaning: "Air curls from high to low pressure around a wing tip and leaves a rotating trail."
category: "Aero effects"
purpose: "shows lift and speed behind wings"
data_prerequisites: "wing tip positions, aircraft forward axis"
math: "angle = side*u*turns*2pi + strand offset; radius grows with u; brightness (1-u)^1.5."
algorithm: "1 for each tip build 3 strands. 2 parametric spiral along +Z (behind). 3 parent the group to the aircraft."
apis_shaders: "wingtipVortices(); Line, vertex colours, additive blending"
integration: "aircraft.add(wingtipVortices()); animate by rotating each side about Z with time."
best_use: "banking jets, race cars with aerofoils, dramatic fly-pasts"
avoid: "stationary or slow objects"
performance_cost: "low; demo frame 14 ms off, 18 ms on (540x960, CPU rendering, one sample)"
failure_modes: "trail in front of the plane; aliasing flicker."
detection: "still shows spiral ahead of the nose; lines shimmer in video."
repair: "check +Z is behind; use tubes of radius 0.01 instead of 1px lines."
validation: "spiral starts exactly at both tips and fades to nothing."
fallback: "two thin fading tubes"
test_result: "passed; picture difference 1.08"
```

Code (part of `src/fx/particles.js`):

<!-- file: src/fx/particles.js part 8/15 -->
````js
// #region T07
/** Wingtip vortices: two trails that spiral behind the wing tips, widening and fading with age. */
export function wingtipVortices({ halfSpan = 1.3, length = 7, turns = 9, radius = 0.22 } = {}) {
  const group = new THREE.Group();
  for (const side of [-1, 1]) {
    for (let strand = 0; strand < 3; strand++) {
      const pts = [], col = [];
      for (let i = 0; i <= 300; i++) {
        const u = i / 300, a = side * u * turns * Math.PI * 2 + strand * 2.094, r = radius * Math.min(1, u * 3) * (0.6 + u);
        pts.push(side * halfSpan + Math.cos(a) * r, Math.sin(a) * r - u * 0.25, u * length);
        const k = (1 - u) ** 1.5; col.push(k, k, k);
      }
      const g = new THREE.BufferGeometry(); g.setAttribute('position', new THREE.Float32BufferAttribute(pts, 3)); g.setAttribute('color', new THREE.Float32BufferAttribute(col, 3));
      group.add(new THREE.Line(g, new THREE.LineBasicMaterial({ vertexColors: true, transparent: true, blending: THREE.AdditiveBlending, depthWrite: false })));
    }
  }
  return group; // +Z points BEHIND the aircraft
}
// #endregion
````

### T08 Shock Diamonds

```yaml
meaning: "Pressure waves in a supersonic jet heat the gas at regular intervals."
category: "Aero effects"
purpose: "supersonic exhaust with bright repeating cells"
data_prerequisites: "nozzle position and direction"
math: "cell = fract(u*cells-0.25); brightness = (1-|cell-0.5|*2)^3 * facing^2 * (1-u)."
algorithm: "1 cylinder along -Y from the nozzle. 2 pinch radius periodically. 3 shader draws body and diamonds. 4 update(t) for shimmer."
apis_shaders: "shockDiamonds(); ShaderMaterial; CylinderGeometry"
integration: "nozzle.add(d.group); call d.update(t) each frame; add a point light for the glow."
best_use: "rocket or afterburner close-ups"
avoid: "car exhaust, candles, any subsonic flame"
performance_cost: "low; demo frame 23 ms off, 49 ms on (540x960, CPU rendering, one sample)"
failure_modes: "looks like a solid stick; sorting artefacts."
detection: "no dark gaps between cells; hard edges."
repair: "keep depthWrite false and additive blending; raise the exponent."
validation: "still shows at least 4 distinct bright cells fading downstream."
fallback: "emitter (T69) with orange sprites"
test_result: "passed; picture difference 7.49"
```

Code (part of `src/fx/particles.js`):

<!-- file: src/fx/particles.js part 10/15 -->
````js
// #region T08
/** Shock diamonds: bright cells at a regular spacing along a supersonic exhaust. */
export function shockDiamonds({ length = 3.4, radius = 0.3, cells = 6, color = 0xffa050 } = {}) {
  const m = new THREE.ShaderMaterial({
    transparent: true, depthWrite: false, side: THREE.DoubleSide, blending: THREE.AdditiveBlending,
    uniforms: { t: { value: 0 }, cells: { value: cells }, col: { value: new THREE.Color(color) } },
    vertexShader: 'varying vec2 vUv; varying vec3 vN, vV; void main(){ vUv = uv; vec4 mv = modelViewMatrix*vec4(position,1.0); vN = normalize(normalMatrix*normal); vV = -mv.xyz; gl_Position = projectionMatrix*mv; }',
    fragmentShader: `uniform float t, cells; uniform vec3 col; varying vec2 vUv; varying vec3 vN, vV;
      void main(){ float u = 1.0 - vUv.y;                       // 0 at the nozzle
        float face = abs(dot(normalize(vN), normalize(vV)));    // thicker in the middle of the jet
        float cell = fract(u * cells - 0.25 + 0.01 * sin(t * 40.0));
        float diamond = pow(1.0 - abs(cell - 0.5) * 2.0, 3.0) * pow(face, 2.0);
        float body = pow(face, 1.5) * 0.35;
        gl_FragColor = vec4((col * body + vec3(1.0, 0.92, 0.75) * diamond * 1.4) * (1.0 - u), 1.0); }`,
  });
  const g = new THREE.CylinderGeometry(radius, radius * 0.55, length, 48, 80, true);
  const p = g.attributes.position;
  for (let i = 0; i < p.count; i++) { const u = 0.5 - p.getY(i) / length, pinch = 1 - 0.28 * Math.abs(Math.sin(u * cells * Math.PI)) * (1 - u); p.setX(i, p.getX(i) * pinch); p.setZ(i, p.getZ(i) * pinch); }
  g.computeVertexNormals();
  const mesh_ = new THREE.Mesh(g, m); mesh_.position.y = -length / 2; // nozzle at the group origin, jet points down
  const group = new THREE.Group(); group.add(mesh_);
  return { group, update: (t) => { m.uniforms.t.value = t; } };
}
// #endregion
````

### T09 Vapor Cone

```yaml
meaning: "Pressure drops behind a shock cool moist air until it condenses for an instant."
category: "Aero effects"
purpose: "white condensation cone at transonic speed"
data_prerequisites: "flight axis, a mach timeline"
math: "strength = max(0,1-|mach-0.98|*8); rim alpha = (1-|N.V|)^1.2."
algorithm: "1 open cylinder, small radius front, large back. 2 streak noise scrolling along the axis. 3 drive strength with mach."
apis_shaders: "vaporCone(); update(t,mach)"
integration: "rotate the cone so its narrow end points forward; mach = keyframed function of t."
best_use: "the single \"breaking the sound barrier\" beat"
avoid: "low speed, repeated use, dry space scenes"
performance_cost: "low; demo frame 17 ms off, 46 ms on (540x960, CPU rendering, one sample)"
failure_modes: "looks like a lampshade; stays visible for the whole shot."
detection: "crisp edge; strength never 0."
repair: "add noise, fade both ends; tie to mach."
validation: "visible only for mach 0.86..1.10."
fallback: "expanding ring plus camera shake and flash"
test_result: "passed; picture difference 8.24"
```

Code (part of `src/fx/particles.js`):

<!-- file: src/fx/particles.js part 12/15 -->
````js
// #region T09
/** Vapor cone: a thin noisy condensation shell that appears around an object near the speed of sound. */
export function vaporCone({ radius = 1.2, height = 1.3 } = {}) {
  const m = new THREE.ShaderMaterial({
    transparent: true, depthWrite: false, side: THREE.DoubleSide,
    uniforms: { t: { value: 0 }, strength: { value: 1 } },
    vertexShader: 'varying vec2 vUv; varying vec3 vN, vV; void main(){ vUv = uv; vec4 mv = modelViewMatrix*vec4(position,1.0); vN = normalize(normalMatrix*normal); vV = -mv.xyz; gl_Position = projectionMatrix*mv; }',
    fragmentShader: `uniform float t, strength; varying vec2 vUv; varying vec3 vN, vV;
      float h(vec2 p){ return fract(sin(dot(p, vec2(127.1,311.7)))*43758.5453); }
      float n(vec2 p){ vec2 i = floor(p), f = fract(p); f = f*f*(3.0-2.0*f); return mix(mix(h(i),h(i+vec2(1,0)),f.x), mix(h(i+vec2(0,1)),h(i+vec2(1,1)),f.x), f.y); }
      void main(){ float edge = pow(1.0 - abs(dot(normalize(vN), normalize(vV))), 1.2);
        float noise = n(vec2(vUv.x*60.0, vUv.y*8.0 - t*25.0)) * 0.6 + n(vec2(vUv.x*140.0, vUv.y*20.0 - t*40.0)) * 0.4;
        float band = smoothstep(0.0, 0.25, vUv.y) * smoothstep(1.0, 0.55, vUv.y);
        gl_FragColor = vec4(vec3(0.95, 0.97, 1.0), clamp((edge + 0.25) * band * noise * 1.3 * strength, 0.0, 0.9)); }`,
  });
  const cone = new THREE.Mesh(new THREE.CylinderGeometry(radius * 0.25, radius, height, 64, 16, true), m);
  return { mesh: cone, update: (t, mach = 1) => { m.uniforms.t.value = t; m.uniforms.strength.value = Math.max(0, 1 - Math.abs(mach - 0.98) * 8); } };
}
// #endregion
````

### T10 Wave Function Collapse

```yaml
meaning: "Repeatedly fix the most constrained cell and remove choices that no longer fit its neighbours."
category: "Procedural"
purpose: "non-repeating but consistent layouts (streets, pipes, floor tiles)"
data_prerequisites: "tiles with 4 edge labels and weights, seed"
math: "entropy approximated by remaining option count; neighbour edge labels must be equal."
algorithm: "1 all options everywhere. 2 pick the cell with fewest options >1. 3 weighted seeded choice. 4 propagate with a stack. 5 on contradiction restart, then throw."
apis_shaders: "wfc(tiles,w,h,seed)"
integration: "place one reusable module per returned name; instance repeated modules."
best_use: "city road grids, dungeon or panel layouts built once"
avoid: "hero compositions that need exact placement"
performance_cost: "low; demo frame 54 ms off, 50 ms on (540x960, CPU rendering, one sample)"
failure_modes: "\"no solution\" error; monotonous output."
detection: "thrown error; one tile dominates."
repair: "add a blank tile fitting all-zero edges; adjust weights; change seed."
validation: "zero mismatched edges; same seed gives the same grid."
fallback: "hand-written grid array"
test_result: "passed; picture difference 9.85; 0 mismatched edges"
```

Code (part of `src/fx/geometry.js`):

<!-- file: src/fx/geometry.js part 2/15 -->
````js
// #region T10
/** Wave Function Collapse, tiled model: pick the most constrained cell, choose a tile, remove impossible neighbours.
 *  tiles: [{ name, weight, edges:[north,east,south,west] }] - two neighbours must have the SAME edge label. */
export function wfc(tiles, w, h, seed = 1, attempts = 20) {
  const R = rand(seed), D = [[0, -1, 0, 2], [1, 0, 1, 3], [0, 1, 2, 0], [-1, 0, 3, 1]];
  for (let a = 0; a < attempts; a++) {
    const cells = Array.from({ length: w * h }, () => tiles.map((_, i) => i));
    let failed = false;
    const propagate = (start) => {
      const stack = [start];
      while (stack.length && !failed) {
        const c = stack.pop(), x = c % w, y = (c / w) | 0;
        for (const [dx, dy, mine, theirs] of D) {
          const nx = x + dx, ny = y + dy;
          if (nx < 0 || ny < 0 || nx >= w || ny >= h) continue;
          const n = ny * w + nx, allowed = new Set(cells[c].map((t) => tiles[t].edges[mine]));
          const next = cells[n].filter((t) => allowed.has(tiles[t].edges[theirs]));
          if (next.length !== cells[n].length) { cells[n] = next; if (!next.length) failed = true; else stack.push(n); }
        }
      }
    };
    for (;;) {
      let best = -1;
      for (let i = 0; i < cells.length; i++) if (cells[i].length > 1 && (best < 0 || cells[i].length < cells[best].length)) best = i;
      if (best < 0 || failed) break;
      let r = R() * cells[best].reduce((s, t) => s + (tiles[t].weight ?? 1), 0);
      cells[best] = [cells[best].find((t) => (r -= tiles[t].weight ?? 1) <= 0) ?? cells[best][0]];
      propagate(best);
    }
    if (!failed) return cells.map((c) => tiles[c[0]].name);
  }
  throw new Error('wfc: no solution - add a tile that fits every edge (for example a blank one)');
}
// #endregion
````

### T11 Interior Mapping

```yaml
meaning: "The wall stays flat but the shader calculates what a room behind it would show."
category: "Materials"
purpose: "rooms with depth behind flat windows"
data_prerequisites: "flat facade plane with 0..1 UVs"
math: "ray origin = cell position on the front face; t = min distance to side, floor/ceiling and back planes."
algorithm: "1 view vector in local space. 2 local cell coordinate -1..1. 3 intersect 3 planes. 4 colour by the plane hit, per-cell hash."
apis_shaders: "interiorMaterial({rooms,depth}); ShaderMaterial"
integration: "one PlaneGeometry per facade, one shared material."
best_use: "city buildings at medium and far distance"
avoid: "a window the camera enters or a character stands behind"
performance_cost: "low; demo frame 35 ms off, 38 ms on (540x960, CPU rendering, one sample)"
failure_modes: "rooms swim or invert; shimmer far away."
detection: "walls move opposite to parallax; noisy pixels in wide shots."
repair: "compute camera in local space; fewer rooms or fade to flat colour with distance."
validation: "two camera angles show different side walls."
fallback: "emissive window map (T24)"
test_result: "passed; picture difference 22.12"
```

Code (part of `src/fx/materials.js`):

<!-- file: src/fx/materials.js part 22/27 -->
````js
// #region T11
/** Interior mapping: a flat wall shows rooms with real parallax. A ray hits imaginary room planes; no geometry. */
export function interiorMaterial({ rooms = 4, depth = 1 } = {}) {
  return new THREE.ShaderMaterial({
    uniforms: { rooms: { value: rooms }, depth: { value: depth } },
    vertexShader: 'varying vec2 vUv; varying vec3 vView; void main(){ vUv = uv; vec3 camLocal = (inverse(modelMatrix)*vec4(cameraPosition,1.0)).xyz; vView = position - camLocal; gl_Position = projectionMatrix*modelViewMatrix*vec4(position,1.0); }',
    fragmentShader: `uniform float rooms, depth; varying vec2 vUv; varying vec3 vView;
      float h(vec2 p){ return fract(sin(dot(p, vec2(127.1,311.7)))*43758.5453); }
      void main(){
        vec2 cell = floor(vUv*rooms), local = fract(vUv*rooms);
        vec3 ro = vec3(local*2.0-1.0, 1.0), rd = normalize(vView * vec3(1.0, 1.0, 1.0/depth));
        vec3 t3 = (vec3(sign(rd.x), sign(rd.y), -1.0) - ro) / rd;   // distance to side, floor/ceiling, back planes
        float t = min(min(t3.x, t3.y), t3.z); vec3 p = ro + rd*t;
        vec3 wall = 0.25 + 0.55*vec3(h(cell), h(cell+7.0), h(cell+13.0));
        vec3 c = t == t3.z ? wall : (t == t3.y ? (p.y < 0.0 ? vec3(0.32,0.2,0.12) : vec3(0.75)) : wall*0.65);
        float lamp = step(0.45, h(cell+3.0)); c *= mix(0.25, 1.1, lamp) * (0.55 + 0.45*(p.z*0.5+0.5));
        vec2 f = abs(local-0.5); if (max(f.x,f.y) > 0.44 || f.x < 0.012) c = vec3(0.08,0.09,0.11);  // window frame
        gl_FragColor = vec4(c, 1.0);
      }`,
  });
}
// #endregion
````

### T12 Quaternion Rotation

```yaml
meaning: "A 4-number rotation that interpolates along the shortest arc."
category: "Animation"
purpose: "rotations that never flip or wobble"
data_prerequisites: "unit quaternions"
math: "q = (axis*sin(a/2), cos(a/2)); combined = parent*child; slerp keeps constant angular speed."
algorithm: "1 build per-axis quaternions. 2 multiply in a fixed order. 3 slerp between keys. 4 never lerp Euler triples."
apis_shaders: "orient(q0,q1,u); quatAim(from,to); Quaternion.slerp/setFromAxisAngle"
integration: "perform.js builds joint rotations this way from degree channels."
best_use: "every joint, camera orientation blend, object tumbling"
avoid: "storing authoring values as quaternions (author in degrees, convert once)"
performance_cost: "low; demo frame 25 ms off, 24 ms on (540x960, CPU rendering, one sample)"
failure_modes: "limb spins the long way; gimbal flip."
detection: "validate() reports a joint pop above 24 degrees per frame."
repair: "slerp from the previous quaternion; keep multiplication order fixed."
validation: "half-way rotation equals half the angle and stays unit length."
fallback: "a single-axis angle"
test_result: "passed; picture difference 3.89; half way = half the angle, unit length"
```

Code (part of `src/fx/motion.js`):

<!-- file: src/fx/motion.js part 2/15 -->
````js
// #region T12
/** Rotations: build from axis+angle, combine by multiplying, blend with slerp. Never lerp Euler angles. */
export function orient(q0, q1, u) { return q0.clone().slerp(q1, u); }
export const quatAim = (from, to) => new THREE.Quaternion().setFromUnitVectors(from.clone().normalize(), to.clone().normalize());
// #endregion
````

### T13 Strata Noise

```yaml
meaning: "Sediment layers of different colour stacked by height."
category: "Terrain"
purpose: "layered rock bands that read as geology"
data_prerequisites: "terrain or cliff with enough vertices"
math: "index = floor((y + (fbm-0.5)*0.22)/thickness) mod layers."
algorithm: "1 bend height with noise. 2 divide by thickness. 3 wrap the index. 4 write vertex colour."
apis_shaders: "strataColor(out,x,y,z); vertex colours"
integration: "pass as heightMesh colorFn."
best_use: "canyons, cliffs, cut-away ground"
avoid: "grass fields, snow"
performance_cost: "low; demo frame 68 ms off, 66 ms on (540x960, CPU rendering, one sample)"
failure_modes: "ragged saw-tooth bands; identical repeating stripes."
detection: "zig-zag edges; obvious period."
repair: "denser mesh or colour in the shader; vary thickness by noise."
validation: "bands continuous around the landform."
fallback: "horizontal stripes without noise"
test_result: "passed; picture difference 13.51"
```

Code (part of `src/fx/terrain.js`):

<!-- file: src/fx/terrain.js part 8/21 -->
````js
// #region T13
/** Strata: horizontal rock layers. Colour depends on height, with noise bending the layer lines. */
export function strataColor(out, x, y, z, layers = [0x8c5a3c, 0xc08a5a, 0x6e4632, 0xd9b384, 0x9a6a48], thickness = 0.18) {
  const bent = y + (fbm(x * 1.3, z * 1.3, 3, 11) - 0.5) * 0.22;
  return out.set(layers[((Math.floor(bent / thickness) % layers.length) + layers.length) % layers.length]);
}
// #endregion
````

### T14 Boolean Cuts

```yaml
meaning: "Subtract one outline from another before giving it thickness."
category: "Geometry"
purpose: "real windows, doors and openings"
data_prerequisites: "hole rectangles or ellipses fully inside the outline"
math: "holes wind opposite to the outer contour; triangulation handles the rest."
algorithm: "1 outline. 2 add each hole path. 3 extrude. 4 compute UVs if textured (boxUV)."
apis_shaders: "wallWithHoles(w,h,depth,holes); THREE.Shape, Path, ExtrudeGeometry"
integration: "sets.js room wall uses this for its window."
best_use: "walls, panels, plates, signs"
avoid: "arbitrary 3D subtraction (no CSG library here)"
performance_cost: "low; demo frame 44 ms off, 42 ms on (540x960, CPU rendering, one sample)"
failure_modes: "missing faces; z-fighting; hole touching the edge."
detection: "geometryProblems() reports degenerate triangles; flicker in the opening."
repair: "keep 0.05 m margin; never overlap two holes."
validation: "object behind is visible through the hole from the camera."
fallback: "build the wall from 4 boxes around the opening"
test_result: "passed; picture difference 7.04"
```

Code (part of `src/fx/geometry.js`):

<!-- file: src/fx/geometry.js part 4/15 -->
````js
// #region T14
/** Boolean cut, 2.5D form: a flat shape with holes, extruded. Exact, watertight, ideal for walls and windows. */
export function wallWithHoles(w, h, depth, holes) {
  const s = new THREE.Shape();
  s.moveTo(-w / 2, 0); s.lineTo(w / 2, 0); s.lineTo(w / 2, h); s.lineTo(-w / 2, h); s.closePath();
  for (const { x, y, w: hw, h: hh, round = false } of holes) {
    const p = new THREE.Path();
    if (round) p.absellipse(x, y, hw / 2, hh / 2, 0, Math.PI * 2, true);
    else { p.moveTo(x - hw / 2, y - hh / 2); p.lineTo(x - hw / 2, y + hh / 2); p.lineTo(x + hw / 2, y + hh / 2); p.lineTo(x + hw / 2, y - hh / 2); p.closePath(); }
    s.holes.push(p);
  }
  return new THREE.ExtrudeGeometry(s, { depth, bevelEnabled: false, curveSegments: 24 });
}
// #endregion
````

### T15 Moonlight

```yaml
meaning: "Night is shown by colour and contrast, not by turning the brightness to zero."
category: "Atmosphere"
purpose: "night that stays readable"
data_prerequisites: "scene without day lights"
math: "key intensity about 1.1-1.7, fill 0.9-1.35, colour 0x9fb8ff."
algorithm: "1 remove day lights. 2 add key and fill. 3 add disc and halo in the key direction."
apis_shaders: "moonlight(scene,dir); DirectionalLight, HemisphereLight"
integration: "set light:'night' in the shot; add practical lamps for faces."
best_use: "night exteriors"
avoid: "interiors lit by lamps (use lamps as key instead)"
performance_cost: "low; demo frame 28 ms off, 37 ms on (540x960, CPU rendering, one sample)"
failure_modes: "black unreadable faces; grey dead skin."
detection: "face luminance close to background."
repair: "warm ground colour in the hemisphere light, stronger rim."
validation: "eyes and mouth readable in a 270px thumbnail."
fallback: "the `night` light preset"
test_result: "passed; picture difference 102.61"
```

Code (part of `src/fx/atmosphere.js`):

<!-- file: src/fx/atmosphere.js part 6/21 -->
````js
// #region T15
/** Moonlight: dim bluish key from high up, dark warm ground bounce, visible moon disc with a soft halo. */
export function moonlight(sc, dir = new THREE.Vector3(-3, 5, -6)) {
  const key = new THREE.DirectionalLight(0x9fb8ff, 1.1); key.position.copy(dir);
  const fill = new THREE.HemisphereLight(0x2a3a70, 0x140f14, 0.9);
  const moon = new THREE.Mesh(new THREE.SphereGeometry(1.1, 24, 16), new THREE.MeshBasicMaterial({ color: 0xf2f4ff, fog: false }));
  moon.position.copy(dir).normalize().multiplyScalar(40);
  const halo = new THREE.Mesh(new THREE.SphereGeometry(2.6, 24, 16), new THREE.MeshBasicMaterial({ color: 0x6f86d8, transparent: true, opacity: 0.18, depthWrite: false, fog: false }));
  halo.position.copy(moon.position);
  sc.background = new THREE.Color(0x070b1e);
  sc.add(key, fill, moon, halo);
}
// #endregion
````

### T16 GPU Instancing

```yaml
meaning: "The GPU draws the same mesh many times from a list of transforms."
category: "Performance"
purpose: "thousands of repeated objects at one draw call"
data_prerequisites: "one geometry and one material for all copies"
math: "instance world = model * instanceMatrix."
algorithm: "1 create with count. 2 fill matrices from a seeded place(i,dummy). 3 needsUpdate. 4 computeBoundingSphere."
apis_shaders: "instanced(geo,mat,count,place); setMatrixAt, setColorAt"
integration: "sets.js instances()."
best_use: "grass, windows, bolts, crowds of identical props"
avoid: "fewer than about 20 copies; objects with different geometry"
performance_cost: "low; demo frame 80 ms off, 100 ms on (540x960, CPU rendering, one sample)"
failure_modes: "all copies at the origin; whole group culled."
detection: "one visible object; group vanishes at screen edges."
repair: "call updateMatrix before setMatrixAt; recompute bounding sphere."
validation: "renderer.info.render.calls stays under 10 for the group."
fallback: "merge geometries once"
test_result: "passed; picture difference 0; draw calls 591 -> 2"
```

Code (part of `src/fx/geometry.js`):

<!-- file: src/fx/geometry.js part 6/15 -->
````js
// #region T16
/** GPU instancing: one geometry, one draw call, thousands of placements. */
export function instanced(geometry, material, count, place) {
  const m = new THREE.InstancedMesh(geometry, material, count), d = new THREE.Object3D(), c = new THREE.Color();
  for (let i = 0; i < count; i++) {
    const color = place(i, d);
    d.updateMatrix(); m.setMatrixAt(i, d.matrix);
    if (color !== undefined) m.setColorAt(i, c.set(color));
  }
  m.instanceMatrix.needsUpdate = true;
  m.computeBoundingSphere();
  return m;
}
// #endregion
````

### T17 Blackbody Color

```yaml
meaning: "Hot bodies glow orange when cooler and blue when hotter."
category: "Lighting"
purpose: "physically plausible lamp, fire and sky colours"
data_prerequisites: "temperature 1000-40000"
math: "piecewise log and power fit (Helland)."
algorithm: "1 divide by 100. 2 compute each channel. 3 clamp 0..255. 4 convert from sRGB."
apis_shaders: "blackbody(kelvin)"
integration: "lamp(pos,{kelvin})."
best_use: "every practical light, flames, hot metal"
avoid: "fantasy or neon colours"
performance_cost: "low; demo frame 33 ms off, 24 ms on (540x960, CPU rendering, one sample)"
failure_modes: "washed or over-saturated colour."
detection: "6500 K is not near white."
repair: "keep the SRGBColorSpace argument."
validation: "1800 K is red>blue, 12000 K is blue>red."
fallback: "fixed hex palette"
test_result: "passed; picture difference 11.4; 1800K warm, 12000K cool"
```

Code (part of `src/fx/light.js`):

<!-- file: src/fx/light.js part 4/25 -->
````js
// #region T17
/** Colour of a glowing body at a given temperature (Tanner Helland's fit, valid about 1000K to 40000K). */
export function blackbody(kelvin) {
  const k = Math.min(40000, Math.max(1000, kelvin)) / 100, c = (v) => Math.min(255, Math.max(0, v)) / 255;
  const r = k <= 66 ? 255 : 329.698727446 * Math.pow(k - 60, -0.1332047592);
  const g = k <= 66 ? 99.4708025861 * Math.log(k) - 161.1195681661 : 288.1221695283 * Math.pow(k - 60, -0.0755148492);
  const b = k >= 66 ? 255 : k <= 19 ? 0 : 138.5177312231 * Math.log(k - 10) - 305.0447927307;
  return new THREE.Color().setRGB(c(r), c(g), c(b), THREE.SRGBColorSpace);
}
// #endregion
````

### T18 Inverse Square Falloff

```yaml
meaning: "Twice as far gives a quarter of the light."
category: "Lighting"
purpose: "pools of light that fade naturally with distance"
data_prerequisites: "scene units in metres"
math: "E = I/d^2."
algorithm: "1 place at the bulb. 2 decay=2. 3 range slightly beyond what must be lit."
apis_shaders: "lamp(position,{candela,range}); PointLight(color,intensity,distance,2)"
integration: "park the light inside the lamp model and give the bulb an emissive material."
best_use: "lamps, candles, screens"
avoid: "the sun (use directional)"
performance_cost: "low; demo frame 58 ms off, 53 ms on (540x960, CPU rendering, one sample)"
failure_modes: "hot white spot next to the light; nothing lit at distance."
detection: "clipped pixels on nearby wall; black actor 4 m away."
repair: "move the light 0.2 m off surfaces; raise candela, not decay=0."
validation: "irradiance(I,1)/irradiance(I,2) = 4."
fallback: "baked radial gradient card"
test_result: "passed; picture difference 8.53; 2x distance = 1/4 light"
```

Code (part of `src/fx/light.js`):

<!-- file: src/fx/light.js part 6/25 -->
````js
// #region T18
/** Physically correct point light: brightness falls with 1/distance^2 (decay = 2). range = where it is cut off. */
export function lamp(position, { kelvin = 2700, candela = 12, range = 9 } = {}) {
  const l = new THREE.PointLight(blackbody(kelvin), candela, range, 2);
  l.position.copy(position);
  return l;
}
export const irradiance = (candela, distance) => candela / (distance * distance);
// #endregion
````

### T19 Flicker Noise

```yaml
meaning: "Small irregular brightness changes that repeat exactly on re-render."
category: "Lighting"
purpose: "living flames and faulty bulbs"
data_prerequisites: "render time t"
math: "1 - depth*(0.6*valueNoise(11t) + 0.25*sin23t + 0.15*sin7.3t mapped to 0..1)."
algorithm: "1 compute factor. 2 multiply base intensity, never accumulate. 3 one seed per source."
apis_shaders: "flicker(t,seed,depth)"
integration: "set update(t): light.intensity = base*flicker(t,id)."
best_use: "fire, candles, neon failure, horror beats"
avoid: "key light on a face for long shots (tiring)"
performance_cost: "low; demo frame 50 ms off, 50 ms on (540x960, CPU rendering, one sample)"
failure_modes: "strobing; different result on re-render."
detection: "brightness jumps above 40% between frames; segment seams differ."
repair: "lower depth and frequency; never use Math.random."
validation: "same t returns the same value."
fallback: "constant intensity"
test_result: "passed; picture difference 1.42; deterministic"
```

Code (part of `src/fx/light.js`):

<!-- file: src/fx/light.js part 8/25 -->
````js
// #region T19
/** Flame flicker as a PURE function of time (two sines + noise). Same t = same value in every render. */
export function flicker(t, seed = 0, depth = 0.35) {
  const h = (i) => { const x = Math.sin((i + seed * 57.3) * 127.1) * 43758.5453; return x - Math.floor(x); };
  const x = t * 11, i = Math.floor(x), f = x - i, n = h(i) + (h(i + 1) - h(i)) * f * f * (3 - 2 * f);
  return 1 - depth * (0.6 * n + 0.25 * (0.5 + 0.5 * Math.sin(t * 23 + seed)) + 0.15 * (0.5 + 0.5 * Math.sin(t * 7.3)));
}
// #endregion
````

### T20 Heat Haze

```yaml
meaning: "Hot air bends light unevenly."
category: "Atmosphere"
purpose: "shimmering hot air"
data_prerequisites: "HDR render target"
math: "offset = (noise-0.5)*amount*mask; amount 0.008-0.016."
algorithm: "1 render. 2 build vertical mask. 3 offset the lookup."
apis_shaders: "HAZE_FRAG with post(); uniforms t, amount, top"
integration: "apply before captions (captions are 2D and stay sharp)."
best_use: "desert, engines, fire foreground"
avoid: "faces and captions inside the mask"
performance_cost: "low; demo frame 55 ms off, 57 ms on (540x960, CPU rendering, one sample)"
failure_modes: "whole frame wobbles like water."
detection: "straight verticals bend visibly."
repair: "halve amount, lower `top`."
validation: "difference confined to the masked band."
fallback: "none needed; drop it"
test_result: "passed; picture difference 0.64"
```

Code (part of `src/fx/atmosphere.js`):

<!-- file: src/fx/atmosphere.js part 20/21 -->
````js
// #region T20
/** Heat haze: wobble the finished image with scrolling noise, only inside a chosen screen band. */
export const HAZE_FRAG = `
uniform sampler2D tColor; uniform float t, amount, top;
${TO_SCREEN}
float h(vec2 p){ return fract(sin(dot(p, vec2(41.3, 289.1))) * 45758.5453); }
float n(vec2 p){ vec2 i = floor(p), f = fract(p); f = f*f*(3.0-2.0*f);
  return mix(mix(h(i), h(i+vec2(1,0)), f.x), mix(h(i+vec2(0,1)), h(i+vec2(1,1)), f.x), f.y); }
void main(){
  float mask = smoothstep(top, top - 0.25, vUv.y);      // strongest near the ground
  vec2 off = vec2(n(vUv*vec2(30.0,55.0) - vec2(0.0, t*7.0)), n(vUv*vec2(45.0,35.0) - vec2(0.0, t*9.0))) - 0.5;
  gl_FragColor = vec4(toSRGB(aces(texture2D(tColor, vUv + off * amount * mask).rgb)), 1.0);
}`;
// #endregion
````

### T21 Eye Adaptation

```yaml
meaning: "Exposure chases the right value with a delay."
category: "Post"
purpose: "eyes adjusting when moving between dark and light"
data_prerequisites: "a luminance value per time (authored per shot)"
math: "e += (target-e)*(1-exp(-1/(fps*tau)))."
algorithm: "1 step through all frames once. 2 store. 3 look up by t."
apis_shaders: "adaptationCurve(luminanceAt,duration)"
integration: "renderer.toneMappingExposure = curve(t)."
best_use: "tunnel exit, lights switched on"
avoid: "ordinary cuts (viewers read it as a mistake)"
performance_cost: "low; demo frame 59 ms off, 52 ms on (540x960, CPU rendering, one sample)"
failure_modes: "pumping brightness; depends on render order."
detection: "resumed segment brightness jumps."
repair: "never compute from the previous rendered frame."
validation: "values rise monotonically after a dark step."
fallback: "keyframe exposure directly"
test_result: "passed; picture difference 9.92; exposure 0.49 -> 2.71 -> 3.45"
```

Code (part of `src/fx/light.js`):

<!-- file: src/fx/light.js part 24/25 -->
````js
// #region T21
/** Eye adaptation: exposure follows scene brightness with a delay. Precomputed, so it is frame-order independent. */
export function adaptationCurve(luminanceAt, duration, { fps = 30, tau = 0.8, key = 0.18, min = 0.25, max = 4 } = {}) {
  const out = []; let e = null;
  for (let i = 0; i <= Math.ceil(duration * fps); i++) {
    const want = Math.min(max, Math.max(min, key / Math.max(1e-4, luminanceAt(i / fps))));
    e = e === null ? want : e + (want - e) * (1 - Math.exp(-1 / (fps * tau)));
    out.push(e);
  }
  return (t) => out[Math.min(out.length - 1, Math.max(0, Math.round(t * fps)))];
}
// #endregion
````

### T22 High-Poly Models

```yaml
meaning: "Use as many segments as needed so no edge shows a corner, and no more."
category: "Geometry"
purpose: "smooth silhouettes where the viewer can see them"
data_prerequisites: "camera distance and field of view"
math: "segment angle so that radius_px*(1-cos(pi/n)) < 0.5 px."
algorithm: "1 radius in pixels. 2 solve for n. 3 build geometry."
apis_shaders: "segmentsFor(radius,distance,vfov,screenH)"
integration: "choose once per asset for its closest shot."
best_use: "heads, wheels, domes in close shots"
avoid: "tiny or distant objects"
performance_cost: "low; demo frame 34 ms off, 44 ms on (540x960, CPU rendering, one sample)"
failure_modes: "polygonal outlines; heavy frames."
detection: "corners on silhouettes in close-up stills; triangles above 500k."
repair: "raise or lower segments for that asset only."
validation: "near object asks for more segments than the far one."
fallback: "flatShading with a low-poly style choice"
test_result: "passed; picture difference 4.09; near 115 / far 37 segments"
```

Code (part of `src/fx/geometry.js`):

<!-- file: src/fx/geometry.js part 8/15 -->
````js
// #region T22
/** High-poly = enough segments that the silhouette has no corners AT ITS SCREEN SIZE, and no more. */
export function segmentsFor(radius, distance, vfovDeg, screenH, maxPixelError = 0.5) {
  const px = (radius / (distance * Math.tan((vfovDeg * Math.PI) / 360))) * (screenH / 2); // radius in pixels
  return Math.max(12, Math.ceil(Math.PI / Math.acos(Math.max(0, 1 - maxPixelError / Math.max(px, 1)))));
}
// #endregion
````

### T23 PBR Textures

```yaml
meaning: "Separate maps for colour, bumps and shine that agree with each other."
category: "Materials"
purpose: "surfaces that respond to light like real material"
data_prerequisites: "UVs, lights, preferably an environment"
math: "metallic-roughness BRDF (GGX), done by three.js."
algorithm: "1 one pattern function returns height and tone. 2 derive each map from it. 3 albedo sRGB, data maps linear."
apis_shaders: "pbrBrickMaterial(); MeshStandardMaterial map/normalMap/roughnessMap"
integration: "share the material across instances; set repeat by real size."
best_use: "walls, floors, hero props"
avoid: "toon 2.5D"
performance_cost: "medium; demo frame 34 ms off, 73 ms on (540x960, CPU rendering, one sample)"
failure_modes: "washed colour; bumps inverted; maps misaligned."
detection: "grey look; mortar appears to stick out."
repair: "fix colour spaces; flip the sign in normalMap; one source function."
validation: "side light shows mortar recessed."
fallback: "flat colour with good geometry"
test_result: "passed; picture difference 18.28"
```

Code (part of `src/fx/materials.js`):

<!-- file: src/fx/materials.js part 8/27 -->
````js
// #region T23
/** A full PBR set from the shared pattern. */
export function pbrBrickMaterial(repeat = 2) {
  const h = (u, v) => brick(((u % 1) + 1) % 1, ((v % 1) + 1) % 1).height;
  const rough = dataTexture(256, (u, v) => { const r = brick(u, v).solid > 0.5 ? 0.62 : 0.95; return [r, r, r]; }, { repeat });
  return new THREE.MeshStandardMaterial({ map: albedoMap(256, repeat), normalMap: normalMap(h, 256, 8, repeat), roughnessMap: rough, roughness: 1, metalness: 0 });
}
// #endregion
````

### T24 Emissive Maps

```yaml
meaning: "Those pixels add their own colour regardless of lights."
category: "Materials"
purpose: "lit windows, screens and signs"
data_prerequisites: "UVs"
math: "out = lit + emissive*map*intensity."
algorithm: "1 draw mask. 2 emissive white. 3 intensity 1-2. 4 add bloom if glow is wanted."
apis_shaders: "windowMaterial(); emissive, emissiveMap, emissiveIntensity"
integration: "one seeded mask texture per building type."
best_use: "night cities, devices, magic runes"
avoid: "using it to brighten a dark scene"
performance_cost: "low; demo frame 33 ms off, 49 ms on (540x960, CPU rendering, one sample)"
failure_modes: "whole object glows; windows identical on every building."
detection: "no dark surround; visible repetition."
repair: "black background in the map; offset UVs per building."
validation: "windows stay bright with all lights off."
fallback: "small unlit quads"
test_result: "passed; picture difference 19.26"
```

Code (part of `src/fx/materials.js`):

<!-- file: src/fx/materials.js part 10/27 -->
````js
// #region T24
/** Emissive map: parts of a surface that give off their own light (windows, screens). Pair with bloom. */
export function windowMaterial(size = 256, lit = 0.45) {
  const on = (i, j) => { const x = Math.sin(i * 127.1 + j * 311.7) * 43758.5453; return x - Math.floor(x) < lit; };
  const emissive = dataTexture(size, (u, v) => {
    const i = Math.floor(u * 6), j = Math.floor(v * 10), x = (u * 6) % 1, y = (v * 10) % 1;
    return x > 0.2 && x < 0.8 && y > 0.25 && y < 0.8 && on(i, j) ? [1, 0.82, 0.5] : [0, 0, 0];
  }, { srgb: true });
  return new THREE.MeshStandardMaterial({ color: 0x20242f, roughness: 0.8, emissive: 0xffffff, emissiveMap: emissive, emissiveIntensity: 1.6 });
}
// #endregion
````

### T25 Soft Shadows

```yaml
meaning: "Average several shadow samples to soften the border."
category: "Lighting"
purpose: "shadow edges without stair steps"
data_prerequisites: "shadows already enabled (T46)"
math: "percentage-closer filtering over a kernel; VSM uses depth variance."
algorithm: "1 pick map type by THREE.REVISION. 2 set radius. 3 adjust bias."
apis_shaders: "softShadows(renderer,light,radius); PCFShadowMap / VSMShadowMap"
integration: "look.js makeRenderer and makeLightRig."
best_use: "sun and key shadows in close and medium shots"
avoid: "hard noon or horror looks that want crisp shadows"
performance_cost: "high; demo frame 121 ms off, 317 ms on (540x960, CPU rendering, one sample)"
failure_modes: "light leaking with VSM; acne; detached shadows."
detection: "bright seams under objects; striped surfaces; gap at the feet."
repair: "bias -0.0004, normalBias 0.02; return to PCF."
validation: "count of changed edge pixels above 500 in test."
fallback: "contact blob texture under feet"
test_result: "passed; picture difference 0.23; 7288 shadow-edge pixels softened"
```

Code (part of `src/fx/light.js`):

<!-- file: src/fx/light.js part 14/25 -->
````js
// #region T25
/** Soft shadow edges. r182+: PCFShadowMap is soft and radius works; older: PCFSoftShadowMap. */
export function softShadows(renderer, light, radius = 5) {
  const rev = parseInt(THREE.REVISION, 10);
  renderer.shadowMap.type = rev >= 182 ? THREE.PCFShadowMap : THREE.VSMShadowMap;
  light.shadow.radius = radius; light.shadow.blurSamples = 16; light.shadow.bias = rev >= 182 ? -0.0004 : -0.0001;
}
// #endregion
````

### T26 Planar Reflection

```yaml
meaning: "Render what the floor would see."
category: "Materials"
purpose: "mirror floors and calm water"
data_prerequisites: "flat reflector at y=0, render target"
math: "camera y and look target y negated; texture matrix = bias*proj*view."
algorithm: "1 hide floor. 2 render mirrored into target. 3 show floor. 4 render main view sampling projectively."
apis_shaders: "planarReflection(renderer,scene,camera,floor,w,h)"
integration: "recreate the mirrored camera when the main camera moves; dispose targets at shot end."
best_use: "wet stage, polished hall, lake"
avoid: "uneven or rough ground; no GPU budget (doubles render)"
performance_cost: "low; demo frame 34 ms off, 62 ms on (540x960, CPU rendering, one sample)"
failure_modes: "reflection offset or upside down; recursion."
detection: "reflection not touching the object's base."
repair: "mirror up vector too; hide the reflector in pass one."
validation: "reflected base meets real base."
fallback: "flipped copies of objects under a translucent floor"
test_result: "passed; picture difference 27.81"
```

Code (part of `src/fx/materials.js`):

<!-- file: src/fx/materials.js part 24/27 -->
````js
// #region T26
/** Planar reflection: render the scene again from a camera mirrored through the floor plane y=0. */
export function planarReflection(renderer, sc, cam, floorMesh, w, h) {
  const rt = new THREE.WebGLRenderTarget(w, h, { type: THREE.HalfFloatType });
  const mirror = cam.clone(), matrix = new THREE.Matrix4();
  const dir = cam.getWorldDirection(new THREE.Vector3()), target0 = cam.position.clone().add(dir);
  mirror.position.set(cam.position.x, -cam.position.y, cam.position.z);
  mirror.up.set(0, -1, 0); mirror.lookAt(target0.x, -target0.y, target0.z); mirror.updateMatrixWorld();
  matrix.set(0.5, 0, 0, 0.5, 0, 0.5, 0, 0.5, 0, 0, 0.5, 0.5, 0, 0, 0, 1).multiply(mirror.projectionMatrix).multiply(mirror.matrixWorldInverse);
  floorMesh.material = new THREE.ShaderMaterial({
    uniforms: { tMirror: { value: rt.texture }, m: { value: matrix }, tint: { value: new THREE.Color(0x303848) }, amount: { value: 0.65 } },
    vertexShader: 'uniform mat4 m; varying vec4 vP; void main(){ vec4 w = modelMatrix*vec4(position,1.0); vP = m*w; gl_Position = projectionMatrix*viewMatrix*w; }',
    fragmentShader: `uniform sampler2D tMirror; uniform vec3 tint; uniform float amount; varying vec4 vP;
      ${TO_SCREEN}
      void main(){ gl_FragColor = vec4(toSRGB(mix(tint, texture2DProj(tMirror, vP).rgb, amount)), 1.0); }`,
  });
  return () => {
    floorMesh.visible = false; renderer.setRenderTarget(rt); renderer.render(sc, mirror);
    floorMesh.visible = true; renderer.setRenderTarget(null); renderer.render(sc, cam);
  };
}
// #endregion
````

### T27 Roughness Map

```yaml
meaning: "Per pixel control of highlight sharpness."
category: "Materials"
purpose: "wet and dry patches on one surface"
data_prerequisites: "UVs, a light in reflective position"
math: "effective = roughness * map.g."
algorithm: "1 noise mask. 2 wet 0.08 dry 0.9. 3 assign as linear data."
apis_shaders: "roughnessMap(); material.roughnessMap (green channel), roughness=1"
integration: "combine with environment or a low back light."
best_use: "rain streets, worn metal, polished paths"
avoid: "toon mode"
performance_cost: "low; demo frame 36 ms off, 43 ms on (540x960, CPU rendering, one sample)"
failure_modes: "no visible change; noisy sparkle."
detection: "identical on/off; flickering dots in video."
repair: "set roughness to 1; larger patches, mipmaps on."
validation: "highlight appears only in wet patches."
fallback: "separate glossy puddle meshes"
test_result: "passed; picture difference 17.34"
```

Code (part of `src/fx/materials.js`):

<!-- file: src/fx/materials.js part 6/27 -->
````js
// #region T27
/** Roughness map: wet/polished and dry patches on one surface (green channel is read). Linear data. */
export function roughnessMap(size = 256, repeat = 1) {
  return dataTexture(size, (u, v) => { const wet = fbm(u * 5, v * 5, 4, 2) > 0.52; const r = wet ? 0.08 : 0.9; return [r, r, r]; }, { repeat });
}
// #endregion
````

### T28 Atmospheric Fog

```yaml
meaning: "Fog density decreases with height."
category: "Atmosphere"
purpose: "mist hugging the ground"
data_prerequisites: "materials created by the set"
math: "amount = d*exp(-f*camY)*len*(1-exp(-f*dy))/(f*dy); mix = 1-exp(-amount)."
algorithm: "1 world position varying. 2 integrate along the view ray. 3 mix toward fog colour."
apis_shaders: "heightFog(material,{density,falloff}); onBeforeCompile"
integration: "traverse the set once and patch each material."
best_use: "valleys, graveyards, mornings, depth separation"
avoid: "interiors; combining with heavy exponential fog"
performance_cost: "low; demo frame 35 ms off, 35 ms on (540x960, CPU rendering, one sample)"
failure_modes: "everything milky; horizontal seam."
detection: "faces lose contrast; line at camera height."
repair: "lower density; guard dy near 0."
validation: "tops of pillars clearer than bases."
fallback: "scene.fog"
test_result: "passed; picture difference 14.78"
```

Code (part of `src/fx/atmosphere.js`):

<!-- file: src/fx/atmosphere.js part 10/21 -->
````js
// #region T28
/** Atmospheric (height) fog: thick near the ground, thin above. Patches every standard material. */
export function heightFog(material, { color = 0xc9b7a8, density = 0.16, falloff = 1.1 } = {}) {
  material.onBeforeCompile = (s) => {
    s.uniforms.hfColor = { value: new THREE.Color(color) }; s.uniforms.hfDensity = { value: density }; s.uniforms.hfFalloff = { value: falloff };
    s.vertexShader = 'varying vec3 vHF;\n' + s.vertexShader.replace('#include <fog_vertex>', '#include <fog_vertex>\nvHF = (modelMatrix * vec4(transformed,1.0)).xyz;');
    s.fragmentShader = 'uniform vec3 hfColor; uniform float hfDensity, hfFalloff; varying vec3 vHF;\n' + s.fragmentShader.replace('#include <fog_fragment>', `#include <fog_fragment>
      vec3 ray = vHF - cameraPosition; float len = length(ray);
      float dy = ray.y; dy = abs(dy) < 1e-3 ? 1e-3 : dy;
      // exact integral of density*exp(-falloff*height) along the view ray
      float amount = hfDensity * exp(-hfFalloff * cameraPosition.y) * len * (1.0 - exp(-hfFalloff * dy)) / (hfFalloff * dy);
      gl_FragColor.rgb = mix(gl_FragColor.rgb, pow(hfColor, vec3(1.0/2.2)), 1.0 - exp(-amount));`);
  };
  material.customProgramCacheKey = () => 'heightFog';
  return material;
}
// #endregion
````

### T29 GPU Particles

```yaml
meaning: "The CPU sends nothing per frame except the time."
category: "Particles"
purpose: "rain, snow, dust with tens of thousands of points"
data_prerequisites: "box volume, time uniform"
math: "y = mod(y0 - t*fall*(0.6+seed), top); sway = sin(t+seed*40)*0.15."
algorithm: "1 seeded positions once. 2 shader wraps and sways. 3 size by 1/distance."
apis_shaders: "gpuParticles(); Points, ShaderMaterial"
integration: "update(t) each frame; keep the box around the camera target."
best_use: "weather and ambient dust"
avoid: "particles that must collide or be individually directed"
performance_cost: "medium; demo frame 21 ms off, 56 ms on (540x960, CPU rendering, one sample)"
failure_modes: "points popping; huge blobs near the lens."
detection: "visible wrap edge; white discs."
repair: "larger box; clamp gl_PointSize; disable frustum culling."
validation: "same t gives identical image."
fallback: "emitter (T69) with a few hundred sprites"
test_result: "passed; picture difference 9.12"
```

Code (part of `src/fx/particles.js`):

<!-- file: src/fx/particles.js part 6/15 -->
````js
// #region T29
/** GPU particles: positions are computed in the vertex shader from a seed and time. 100k cost like one mesh. */
export function gpuParticles({ count = 20000, box = [6, 6, 6], fall = 0.6, size = 26, color = 0xdfe8ff, seed = 9 } = {}) {
  const R = rand(seed), pos = new Float32Array(count * 3), s = new Float32Array(count);
  for (let i = 0; i < count; i++) { pos.set([(R() - 0.5) * box[0], R() * box[1], (R() - 0.5) * box[2]], i * 3); s[i] = R(); }
  const g = new THREE.BufferGeometry(); g.setAttribute('position', new THREE.BufferAttribute(pos, 3)); g.setAttribute('seed', new THREE.BufferAttribute(s, 1));
  const m = new THREE.ShaderMaterial({
    transparent: true, depthWrite: false,
    uniforms: { t: { value: 0 }, top: { value: box[1] }, fall: { value: fall }, size: { value: size }, col: { value: new THREE.Color(color) } },
    vertexShader: `attribute float seed; uniform float t, top, fall, size; varying float vA;
      void main(){ vec3 p = position;
        p.y = mod(p.y - t * fall * (0.6 + seed), top);
        p.x += sin(t * (0.5 + seed) + seed * 40.0) * 0.15;
        vec4 mv = modelViewMatrix * vec4(p, 1.0); gl_Position = projectionMatrix * mv;
        gl_PointSize = size * (0.5 + seed) / -mv.z; vA = 0.35 + 0.65 * seed; }`,
    fragmentShader: 'uniform vec3 col; varying float vA; void main(){ float d = length(gl_PointCoord - 0.5); if (d > 0.5) discard; gl_FragColor = vec4(col, vA * smoothstep(0.5, 0.15, d)); }',
  });
  const points = new THREE.Points(g, m); points.frustumCulled = false;
  return { points, update: (t) => { m.uniforms.t.value = t; } };
}
// #endregion
````

### T30 Bloom

```yaml
meaning: "Bright light bleeds into neighbouring pixels."
category: "Post"
purpose: "glow around bright sources"
data_prerequisites: "HDR values above threshold"
math: "keep luminance > threshold, sum blurred mip levels times strength."
algorithm: "1 RenderPass. 2 bloom. 3 OutputPass LAST."
apis_shaders: "bloomComposer(); EffectComposer, RenderPass, UnrealBloomPass, OutputPass"
integration: "replace renderer.render with composer.render for that shot."
best_use: "lamps, magic, screens at night"
avoid: "day scenes, faces, white clothes"
performance_cost: "low; demo frame 123 ms off, 112 ms on (540x960, CPU rendering, one sample)"
failure_modes: "washed out frame; dark image (missing OutputPass)."
detection: "text and faces hazy; gamma looks wrong."
repair: "strength 0.3-0.5, threshold 0.9; always end with OutputPass."
validation: "only emissive objects gain a halo."
fallback: "additive halo sprites (T64)"
test_result: "passed; picture difference 31.76"
```

Code (part of `src/fx/post.js`):

<!-- file: src/fx/post.js part 2/13 -->
````js
// #region T30
/** Bloom: pixels brighter than `threshold` bleed light. Order: RenderPass -> Bloom -> OutputPass (last). */
export function bloomComposer(renderer, sc, cam, w, h, { strength = 0.7, radius = 0.45, threshold = 0.85 } = {}) {
  const c = new EffectComposer(renderer);
  c.setSize(w, h);
  c.addPass(new RenderPass(sc, cam));
  c.addPass(new UnrealBloomPass(new THREE.Vector2(w, h), strength, radius, threshold));
  c.addPass(new OutputPass()); // tone mapping + sRGB happen here
  return c;
}
// #endregion
````

### T31 ACES

```yaml
meaning: "Very bright values compress smoothly toward white."
category: "Post"
purpose: "filmic highlight roll-off"
data_prerequisites: "lit HDR scene"
math: "(x(2.51x+0.03))/(x(2.43x+0.59)+0.14), clamped."
algorithm: "1 set once on the renderer. 2 tune exposure per light preset."
apis_shaders: "useACES(renderer,exposure); ACESFilmicToneMapping"
integration: "look.js makeRenderer."
best_use: "default for every 3D film"
avoid: "flat poster looks that need exact hex colours"
performance_cost: "low; demo frame 31 ms off, 41 ms on (540x960, CPU rendering, one sample)"
failure_modes: "dull or crushed colours; double tone mapping."
detection: "greys where white expected; custom shader differs from the rest."
repair: "in custom shaders include tonemapping and colorspace exactly once."
validation: "aces(10) <= 1 and increasing."
fallback: "NeutralToneMapping"
test_result: "passed; picture difference 10.11; aces(1)=0.804 aces(10)=1.000"
```

Code (part of `src/fx/post.js`):

<!-- file: src/fx/post.js part 4/13 -->
````js
// #region T31
/** ACES filmic tone curve (Narkowicz fit). Bright values roll off softly instead of clipping to flat white. */
export const acesFit = (x) => Math.min(1, Math.max(0, (x * (2.51 * x + 0.03)) / (x * (2.43 * x + 0.59) + 0.14)));
export function useACES(renderer, exposure = 1) { renderer.toneMapping = THREE.ACESFilmicToneMapping; renderer.toneMappingExposure = exposure; }
// #endregion
````

### T32 Color Script

```yaml
meaning: "A written plan of which colours mean which emotion."
category: "Art direction"
purpose: "colour that follows the story"
data_prerequisites: "beat sheet"
math: "c = c*gain + lift*(1-c); then mix with luminance by sat."
algorithm: "1 list beats. 2 assign a grade to each. 3 apply in post or as tint."
apis_shaders: "COLOR_SCRIPT, gradeUniforms(name), GRADE_FRAG"
integration: "store in the visual bible; reference by name."
best_use: "every film"
avoid: "more than 4 grades in a short"
performance_cost: "low; demo frame 58 ms off, 64 ms on (540x960, CPU rendering, one sample)"
failure_modes: "skin turns green or purple; jumps between neighbouring shots."
detection: "contact sheet shows inconsistent skin."
repair: "keep gain within 0.85..1.15; same grade inside one beat."
validation: "contact sheet reads as the planned colour sequence."
fallback: "`grade:[colour,alpha]` soft-light tint in the shot"
test_result: "passed; picture difference 13.4"
```

Code (part of `src/fx/post.js`):

<!-- file: src/fx/post.js part 8/13 -->
````js
// #region T32
/** Color script: one palette + grade per story beat, decided BEFORE building. Applied as lift/gain/saturation. */
export const COLOR_SCRIPT = {
  calm: { gain: [1.0, 0.98, 0.94], lift: [0.02, 0.015, 0.03], sat: 0.95 },
  wonder: { gain: [0.92, 1.0, 1.12], lift: [0.0, 0.02, 0.06], sat: 1.15 },
  danger: { gain: [1.15, 0.9, 0.82], lift: [0.05, 0.0, 0.0], sat: 1.1 },
  loss: { gain: [0.86, 0.9, 0.98], lift: [0.03, 0.035, 0.05], sat: 0.45 },
};
export const GRADE_FRAG = `
uniform sampler2D tColor; uniform vec3 gain, lift; uniform float sat;
${TO_SCREEN}
void main(){
  vec3 c = toSRGB(aces(texture2D(tColor, vUv).rgb));
  c = c * gain + lift * (1.0 - c);
  c = mix(vec3(dot(c, vec3(0.2126, 0.7152, 0.0722))), c, sat);
  gl_FragColor = vec4(clamp(c, 0.0, 1.0), 1.0);
}`;
export const gradeUniforms = (name) => { const g = COLOR_SCRIPT[name]; if (!g) throw new Error(`Unknown grade "${name}"`); return { gain: { value: new THREE.Vector3(...g.gain) }, lift: { value: new THREE.Vector3(...g.lift) }, sat: { value: g.sat } }; };
// #endregion
````

### T33 Parallax Layers

```yaml
meaning: "Near things move across the screen faster than far things."
category: "2.5D"
purpose: "depth from flat art when the camera moves"
data_prerequisites: "at least 3 depths, camera that translates"
math: "screen shift = camera shift / depth."
algorithm: "1 far to near cards. 2 widen far cards. 3 dolly or track the camera."
apis_shaders: "parallaxLayers(layers); ShapeGeometry"
integration: "sets.js `cards` set."
best_use: "the backbone of 2.5D mode"
avoid: "azimuth changes beyond +-25 degrees (cards look thin)"
performance_cost: "low; demo frame 29 ms off, 22 ms on (540x960, CPU rendering, one sample)"
failure_modes: "card edges visible; no sense of depth."
detection: "background colour beyond a card end; all layers moving together."
repair: "width >= visible width + camera travel at that depth; separate z by factors of 2-3."
validation: "two camera x positions show different layer offsets."
fallback: "scale layers at different rates"
test_result: "passed; picture difference 5.62"
```

Code (part of `src/fx/motion.js`):

<!-- file: src/fx/motion.js part 4/15 -->
````js
// #region T33
/** Parallax layers (2.5D): flat cards at different depths; a moving camera makes them slide at different speeds. */
export function parallaxLayers(layers) {
  const g = new THREE.Group();
  for (const { z, color, height, bumps = 3, seed = 1, width = 16 } of layers) {
    const R = rand(seed), s = new THREE.Shape(), phase = R() * 9;
    s.moveTo(-width / 2, -2);
    for (let i = 0; i <= 80; i++) { const x = (i / 80 - 0.5) * width; s.lineTo(x, height + 0.35 * Math.sin((x * bumps) / 3 + phase) + 0.18 * Math.sin(x * bumps + phase * 2)); }
    s.lineTo(width / 2, -2);
    const m = new THREE.Mesh(new THREE.ShapeGeometry(s), new THREE.MeshBasicMaterial({ color }));
    m.position.z = z; g.add(m);
  }
  return g;
}
// #endregion
````

### T34 Atmospheric Perspective

```yaml
meaning: "Far objects lose contrast and take on the air colour."
category: "2.5D"
purpose: "distance read through colour"
data_prerequisites: "sky colour"
math: "k = 1-exp(-d/range), capped 0.92."
algorithm: "1 compute per layer at build. 2 assign colour."
apis_shaders: "aerialTint(color,distance,sky,range)"
integration: "inside the set builder."
best_use: "layered mountains, city silhouettes"
avoid: "interiors"
performance_cost: "low; demo frame 51 ms off, 55 ms on (540x960, CPU rendering, one sample)"
failure_modes: "layers merge into one tone."
detection: "silhouettes unreadable in thumbnails."
repair: "larger range or darker near colour."
validation: "each layer lighter than the one in front."
fallback: "scene.fog"
test_result: "passed; picture difference 39.55"
```

Code (part of `src/fx/atmosphere.js`):

<!-- file: src/fx/atmosphere.js part 12/21 -->
````js
// #region T34
/** Atmospheric perspective: far things lose contrast and shift toward the sky colour. For 2.5D layers. */
export function aerialTint(color, distance, sky = 0x9fc0e8, range = 30) {
  const k = 1 - Math.exp(-Math.max(0, distance) / range);
  return new THREE.Color(color).lerp(new THREE.Color(sky), Math.min(0.92, k));
}
// #endregion
````

### T35 Inverse Kinematics

```yaml
meaning: "Calculate the elbow or knee so the end reaches the target."
category: "Animation"
purpose: "hands and feet land exactly on targets"
data_prerequisites: "bone lengths, target, pole"
math: "law of cosines: along=(l1^2-l2^2+d^2)/2d; height=sqrt(l1^2-along^2)."
algorithm: "1 clamp distance to reach. 2 bend plane from pole. 3 mid and end. 4 convert to bone quaternions."
apis_shaders: "twoBoneIK(root,target,l1,l2,pole); Performer.solve"
integration: "pose channels lIK/rIK with lTo/rTo names; feet baked per shot."
best_use: "planted feet, hand on face or object"
avoid: "free gestures (FK reads better)"
performance_cost: "low; demo frame 28 ms off, 27 ms on (540x960, CPU rendering, one sample)"
failure_modes: "knee flips; leg over-stretched; hand floats."
detection: "validate() reports unreachable floor or pop."
repair: "fixed pole (knees forward, elbows out); move hips down."
validation: "end within 1 mm of target, lengths unchanged."
fallback: "FK angles"
test_result: "passed; picture difference 5.47; end on target, bone lengths kept"
```

Code (part of `src/fx/motion.js`):

<!-- file: src/fx/motion.js part 6/15 -->
````js
// #region T35
/** Analytic two-bone IK. Returns the middle joint (knee/elbow) and the reachable end. pole = bend direction. */
export function twoBoneIK(root, target, l1, l2, pole) {
  const dir = target.clone().sub(root), dist = Math.min(l1 + l2 - 1e-4, Math.max(Math.abs(l1 - l2) + 1e-4, dir.length()));
  dir.normalize();
  const along = (l1 * l1 - l2 * l2 + dist * dist) / (2 * dist), height = Math.sqrt(Math.max(0, l1 * l1 - along * along));
  const bend = pole.clone().addScaledVector(dir, -pole.dot(dir)).normalize(); // part of pole that is square to the limb
  return { mid: root.clone().addScaledVector(dir, along).addScaledVector(bend, height), end: root.clone().addScaledVector(dir, dist) };
}
// #endregion
````

### T36 Squash and Stretch

```yaml
meaning: "Stretch in motion, squash on impact, volume constant."
category: "Animation"
purpose: "weight and impact in cartoon motion"
data_prerequisites: "pivot at the contact point"
math: "(1/sqrt(s), s, 1/sqrt(s))."
algorithm: "1 drive s with a key curve. 2 apply. 3 return to 1."
apis_shaders: "squash(object,s)"
integration: "apply to a wrapper group, not to skinned bones."
best_use: "jumps, bouncing props, surprise pops"
avoid: "realistic faces and rigid objects"
performance_cost: "low; demo frame 30 ms off, 27 ms on (540x960, CPU rendering, one sample)"
failure_modes: "rubber look; feet sink."
detection: "s outside 0.6..1.6; base not on floor."
repair: "smaller range; set pivot to the base."
validation: "scale product equals 1."
fallback: "none"
test_result: "passed; picture difference 6.96; volume stays 1"
```

Code (part of `src/fx/motion.js`):

<!-- file: src/fx/motion.js part 8/15 -->
````js
// #region T36
/** Squash and stretch that keeps volume: if height is multiplied by s, width and depth by 1/sqrt(s). */
export function squash(object, s) { const w = 1 / Math.sqrt(s); object.scale.set(w, s, w); }
// #endregion
````

### T37 Secondary Motion

```yaml
meaning: "A follower that reacts after the leader and settles."
category: "Animation"
purpose: "things that lag and overshoot (hair, ears, antenna, camera settle)"
data_prerequisites: "a pure driver function"
math: "v += (k(target-x) - c v)dt; x += v dt."
algorithm: "1 bake over the shot. 2 read by t."
apis_shaders: "springFollow(driver,duration,{stiffness,damping})"
integration: "hair offset = follow(t) - driver(t)."
best_use: "anything hanging from a moving body"
avoid: "planted feet, contact points"
performance_cost: "low; demo frame 26 ms off, 26 ms on (540x960, CPU rendering, one sample)"
failure_modes: "explosion; result depends on frame order."
detection: "growing oscillation; seam between segments."
repair: "fps>=120 in the bake; never integrate inside render."
validation: "overshoots then within 1% at the end."
fallback: "per-channel time lag"
test_result: "passed; picture difference 1.32; overshoot 1.18 then settles"
```

Code (part of `src/fx/motion.js`):

<!-- file: src/fx/motion.js part 10/15 -->
````js
// #region T37
/** Secondary motion: a damped spring follows a PURE driver. Baked once, so any frame can be read in any order. */
export function springFollow(driver, duration, { stiffness = 90, damping = 9, fps = 120 } = {}) {
  const out = []; let x = driver(0), v = 0; const dt = 1 / fps;
  for (let i = 0; i <= duration * fps; i++) { out.push(x); v += (stiffness * (driver(i * dt) - x) - damping * v) * dt; x += v * dt; }
  return (t) => out[Math.max(0, Math.min(out.length - 1, Math.round(t * fps)))];
}
// #endregion
````

### T38 Procedural Wind

```yaml
meaning: "Tips move, roots stay."
category: "Animation"
purpose: "grass, leaves and cloth that breathe"
data_prerequisites: "geometry with its base at y=0"
math: "offset = (y/h)^2*amp*(sin(t f + phase)+0.3 sin(2.7 t f))."
algorithm: "1 phase from world position. 2 weight by height. 3 displace x."
apis_shaders: "windMaterial(color,{amp,freq,height}); update(t)"
integration: "share one material; call update(t) once per frame."
best_use: "vegetation, flags, hanging cloth"
avoid: "rigid structures"
performance_cost: "low; demo frame 259 ms off, 192 ms on (540x960, CPU rendering, one sample)"
failure_modes: "all plants move together; roots slide."
detection: "synchronous motion; base moves."
repair: "phase from instance matrix; translate geometry so base is y=0."
validation: "bases identical between two times, tips differ."
fallback: "rotate whole plants by a sine"
test_result: "passed; picture difference 5.81"
```

Code (part of `src/fx/motion.js`):

<!-- file: src/fx/motion.js part 12/15 -->
````js
// #region T38
/** Wind: a vertex-shader sway that grows with height, phase-shifted by position so plants do not move together. */
export function windMaterial(color, { amp = 0.22, freq = 1.8, height = 1 } = {}) {
  const uniforms = { t: { value: 0 }, amp: { value: amp }, freq: { value: freq }, h: { value: height } };
  const m = new THREE.MeshStandardMaterial({ color, roughness: 0.9, side: THREE.DoubleSide });
  m.onBeforeCompile = (s) => {
    Object.assign(s.uniforms, uniforms);
    s.vertexShader = 'uniform float t, amp, freq, h;\n' + s.vertexShader.replace('#include <begin_vertex>', `#include <begin_vertex>
      vec4 root = modelMatrix * vec4(0.0,0.0,0.0,1.0);
      #ifdef USE_INSTANCING
        root = modelMatrix * instanceMatrix * vec4(0.0,0.0,0.0,1.0);
      #endif
      float bend = pow(clamp(position.y / h, 0.0, 1.0), 2.0);
      transformed.x += bend * amp * (sin(t*freq + root.x*1.7 + root.z) + 0.3*sin(t*freq*2.7 + root.z*3.1));`);
  };
  return { material: m, update: (t) => { uniforms.t.value = t; } };
}
// #endregion
````

### T39 Rim Lighting

```yaml
meaning: "A bright edge on the side away from the camera."
category: "Lighting"
purpose: "separates the character from the background"
data_prerequisites: "camera azimuth"
math: "azimuth = camera + 150..180 - key offset, elevation about 30."
algorithm: "1 compute per frame from camera. 2 cool colour against warm key."
apis_shaders: "rimLight(camAzimuth); look.js rig.apply(name,focus,camAz)"
integration: "built into the light rig."
best_use: "every character shot"
avoid: "flat front-lit comedy looks"
performance_cost: "low; demo frame 50 ms off, 56 ms on (540x960, CPU rendering, one sample)"
failure_modes: "halo too thick; lights the front."
detection: "face lit from two directions."
repair: "move azimuth farther behind, lower intensity."
validation: "thumbnail silhouette reads against the set."
fallback: "inverted-hull outline"
test_result: "passed; picture difference 34.95"
```

Code (part of `src/fx/light.js`):

<!-- file: src/fx/light.js part 16/25 -->
````js
// #region T39
/** Rim light: a strong light from behind the subject, placed relative to the camera direction. */
export function rimLight(camAzimuthDeg, color = 0xaac8ff, intensity = 4) {
  const a = (camAzimuthDeg + 150) * Math.PI / 180;
  const l = new THREE.DirectionalLight(color, intensity);
  l.position.set(Math.sin(a) * 6, 4, Math.cos(a) * 6);
  return l;
}
// #endregion
````

### T40 Volumetric Light

```yaml
meaning: "Light scattered toward the camera by particles along the view ray."
category: "Atmosphere"
purpose: "visible light beam in dusty air"
data_prerequisites: "cone apex and angle matching a spotlight"
math: "sum over 64 steps of cone falloff * distance falloff * dt."
algorithm: "1 draw the cone back faces. 2 march from the camera. 3 add inside-cone samples above floor."
apis_shaders: "lightBeam({apex,angle,length}); ShaderMaterial BackSide"
integration: "pair with a SpotLight of the same angle."
best_use: "stage spot, street lamp at night, window shaft"
avoid: "bright daylight"
performance_cost: "medium; demo frame 23 ms off, 66 ms on (540x960, CPU rendering, one sample)"
failure_modes: "banding; hard cone edge."
detection: "rings in the beam; crisp triangle."
repair: "more steps or jitter by pixel; soften with smoothstep."
validation: "beam brightest near apex, floor not penetrated."
fallback: "translucent gradient cone"
test_result: "passed; picture difference 6.8"
```

Code (part of `src/fx/atmosphere.js`):

<!-- file: src/fx/atmosphere.js part 16/21 -->
````js
// #region T40
/** Volumetric light: a visible beam. Ray-march a cone in a shader and add the light met on the way. */
export function lightBeam({ apex = new THREE.Vector3(0, 4.5, 0), angle = 0.32, length = 4.6, color = 0xffe0a0, power = 0.55 } = {}) {
  const m = new THREE.ShaderMaterial({
    transparent: true, depthWrite: false, side: THREE.BackSide, blending: THREE.AdditiveBlending,
    uniforms: { apex: { value: apex }, cosA: { value: Math.cos(angle) }, len: { value: length }, col: { value: new THREE.Color(color) }, power: { value: power } },
    vertexShader: 'varying vec3 vW; void main(){ vec4 w = modelMatrix*vec4(position,1.0); vW = w.xyz; gl_Position = projectionMatrix*viewMatrix*w; }',
    fragmentShader: `varying vec3 vW; uniform vec3 apex, col; uniform float cosA, len, power;
      void main(){
        vec3 ro = cameraPosition, rd = normalize(vW - ro); float far = length(vW - ro), sum = 0.0, dt = far / 64.0;
        for (int i = 0; i < 64; i++) {
          vec3 p = ro + rd * (dt * (float(i) + 0.5)); vec3 v = p - apex; float d = length(v);
          float c = dot(v / d, vec3(0.0, -1.0, 0.0));
          if (c > cosA && d < len && p.y > 0.0) sum += smoothstep(cosA, mix(cosA, 1.0, 0.5), c) * (1.0 - d / len) * dt;
        }
        gl_FragColor = vec4(col * sum * power, 1.0);
      }`,
  });
  const cone = new THREE.Mesh(new THREE.ConeGeometry(Math.tan(angle) * length, length, 48, 1, false), m);
  cone.position.set(apex.x, apex.y - length / 2, apex.z);
  return cone;
}
// #endregion
````

### T41 Particle Systems

```yaml
meaning: "A system is several particle systems working as one effect."
category: "Particles"
purpose: "one believable effect made of several behaviours"
data_prerequisites: "emitter (T69)"
math: "each layer has its own life, speed, size, blend mode."
algorithm: "1 additive hot layers first. 2 normal-blended smoke above. 3 one update(t)."
apis_shaders: "campfire(origin); emitter()"
integration: "set.update calls effect.update(t); add a flickering lamp."
best_use: "fire, explosions, engine wash"
avoid: "adding layers that are not visible in the framing"
performance_cost: "medium; demo frame 23 ms off, 91 ms on (540x960, CPU rendering, one sample)"
failure_modes: "smoke glows; grey rectangle sorting."
detection: "smoke brighter than background at night."
repair: "NormalBlending for smoke, depthWrite false."
validation: "each layer identifiable in a still."
fallback: "two emitters"
test_result: "passed; picture difference 5.88"
```

Code (part of `src/fx/particles.js`):

<!-- file: src/fx/particles.js part 4/15 -->
````js
// #region T41
/** Particle SYSTEMS composed into one effect: a campfire = flames + embers + smoke, each its own emitter. */
export function campfire(origin = [0, 0.1, 0]) {
  const parts = [
    emitter({ count: 70, life: 0.7, origin, velocity: [0, 1.5, 0], spread: [0.25, 0.3, 0.25], gravity: 0.4, size: 0.42, color: 0xff7a20, seed: 2 }),
    emitter({ count: 50, life: 1.6, origin, velocity: [0, 1.8, 0], spread: [0.6, 0.6, 0.6], gravity: -0.5, size: 0.06, color: 0xffd080, seed: 3 }),
    emitter({ count: 50, life: 3, origin: [origin[0], origin[1] + 0.8, origin[2]], velocity: [0.15, 0.75, 0], spread: [0.2, 0.15, 0.2], gravity: 0.02, size: 0.4, color: 0x555058, additive: false, seed: 4 }),
  ];
  const group = new THREE.Group(); parts.forEach((p) => group.add(p.group));
  return { group, update: (t) => parts.forEach((p) => p.update(t)) };
}
// #endregion
````

### T42 Hit Stop

```yaml
meaning: "The action freezes briefly, then continues."
category: "Animation"
purpose: "impacts that feel heavy"
data_prerequisites: "list of impact times"
math: "shift accumulates min(hold, t-hit) per passed hit."
algorithm: "1 actionT = hitStop(t,...). 2 pose actors with actionT. 3 camera and captions use t."
apis_shaders: "hitStop(t,hits,hold)"
integration: "only for the objects involved."
best_use: "punch, crash, landing"
avoid: "camera and narration time (never freeze the audio clock)"
performance_cost: "low; demo frame 26 ms off, 23 ms on (540x960, CPU rendering, one sample)"
failure_modes: "audio drift; repeated stutter."
detection: "end of shot action not finished."
repair: "hold 0.06-0.12 s, one or two hits per shot."
validation: "value constant for exactly `hold` seconds."
fallback: "camera shake"
test_result: "passed; picture difference 2.93; holds at 0.6 for 0.1 s, then continues"
```

Code (part of `src/fx/motion.js`):

<!-- file: src/fx/motion.js part 14/15 -->
````js
// #region T42
/** Hit stop: freeze the ACTION for a few frames at an impact, then continue. Only action time is remapped. */
export function hitStop(t, hits, hold = 0.1) {
  let shift = 0;
  for (const at_ of hits) {
    if (t <= at_ + shift) break;
    shift += Math.min(hold, t - (at_ + shift));
  }
  return t - shift;
}
// #endregion
````

### T43 Normal Map

```yaml
meaning: "Fake the direction the surface faces per pixel."
category: "Materials"
purpose: "surface bumps without extra triangles"
data_prerequisites: "UVs, a light at an angle"
math: "n = normalize(-dh/du*s, -dh/dv*s, 1) mapped to 0..1."
algorithm: "1 central differences. 2 encode. 3 keep linear colour space."
apis_shaders: "normalMap(heightAt,size,strength); material.normalMap"
integration: "same pattern function as albedo."
best_use: "bricks, fabric, skin grain, plates"
avoid: "large relief seen on the silhouette (use displacement)"
performance_cost: "low; demo frame 34 ms off, 50 ms on (540x960, CPU rendering, one sample)"
failure_modes: "bumps inverted; shimmering."
detection: "light from left makes right edges bright; noise in motion."
repair: "flip sign; lower strength; mipmaps on."
validation: "relief visible only when the light is angled."
fallback: "bumpMap or real geometry"
test_result: "passed; picture difference 19.08"
```

Code (part of `src/fx/materials.js`):

<!-- file: src/fx/materials.js part 4/27 -->
````js
// #region T43
/** Normal map made from a height function by central differences. Stored as LINEAR data (not sRGB). */
export function normalMap(heightAt, size = 256, strength = 6, repeat = 1) {
  const e = 1 / size;
  return dataTexture(size, (u, v) => {
    const dx = (heightAt(u + e, v) - heightAt(u - e, v)) * strength, dy = (heightAt(u, v + e) - heightAt(u, v - e)) * strength;
    const n = new THREE.Vector3(-dx, -dy, 1).normalize();
    return [n.x * 0.5 + 0.5, n.y * 0.5 + 0.5, n.z * 0.5 + 0.5];
  }, { repeat });
}
// #endregion
````

### T44 Ambient Occlusion

```yaml
meaning: "Places surrounded by geometry receive less ambient light."
category: "Post"
purpose: "contact darkening in creases and under objects"
data_prerequisites: "depth texture"
math: "occlusion += max(dot(n, dir)-0.12,0) with range falloff over 32 spiral samples."
algorithm: "1 view position from depth. 2 normal from neighbours. 3 sample disc. 4 darken."
apis_shaders: "SSAO_FRAG with post(); tanHalf = tan(fov/2)"
integration: "post pass before captions."
best_use: "furniture, walls meeting floors, mechanical detail"
avoid: "faces in close-up, no-GPU draft renders"
performance_cost: "medium; demo frame 218 ms off, 328 ms on (540x960, CPU rendering, one sample)"
failure_modes: "whole floor dark; halos; noise."
detection: "flat ground darkens; dark ring around heads."
repair: "use normals (included); smaller radius; lower strength."
validation: "flat open floor unchanged, junctions darker."
fallback: "painted contact blobs"
test_result: "passed; picture difference 2.46"
```

Code (part of `src/fx/light.js`):

<!-- file: src/fx/light.js part 18/25 -->
````js
// #region T44
/** Screen-space ambient occlusion from the depth buffer. Uses the surface normal, so flat floors stay clean.
 *  Uniforms: radius (world units), strength, tanHalf = tan(fov/2). */
export const SSAO_FRAG = `
uniform sampler2D tColor; uniform vec2 res; uniform float radius, strength, tanHalf;
${TO_SCREEN}
${LINEAR_DEPTH}
vec3 viewPos(vec2 uv){ float z = viewZ(uv); return vec3((uv*2.0-1.0) * vec2(tanHalf*res.x/res.y, tanHalf) * z, -z); }
void main(){
  vec3 p = viewPos(vUv), color = texture2D(tColor, vUv).rgb;
  vec2 px = 1.0 / res;
  // normal from neighbours; take the smaller depth step on each axis so edges do not bend it
  vec3 r = viewPos(vUv + vec2(px.x,0)) - p, l = p - viewPos(vUv - vec2(px.x,0));
  vec3 u = viewPos(vUv + vec2(0,px.y)) - p, d = p - viewPos(vUv - vec2(0,px.y));
  vec3 n = normalize(cross(abs(r.z) < abs(l.z) ? r : l, abs(u.z) < abs(d.z) ? u : d));
  float occ = 0.0, rpx = radius / (2.0 * tanHalf * -p.z) * res.y;   // world radius -> pixels
  float spin = fract(52.98 * fract(dot(gl_FragCoord.xy, vec2(0.0671, 0.0058)))) * 6.283;
  for (int i = 0; i < 32; i++) {
    float a = float(i) * 2.39996 + spin, rr = sqrt((float(i) + 0.5) / 32.0) * rpx;
    vec3 v = viewPos(vUv + vec2(cos(a), sin(a)) * rr * px) - p; float len = length(v);
    occ += max(dot(n, v / max(len, 1e-4)) - 0.12, 0.0) * smoothstep(radius * 1.6, radius * 0.4, len);
  }
  float ao = 1.0 - clamp(occ / 32.0 * strength, 0.0, 0.85);
  gl_FragColor = vec4(toSRGB(aces(color * ao)), 1.0);
}`;
// #endregion
````

### T45 Directional Light

```yaml
meaning: "Parallel rays with one direction everywhere."
category: "Lighting"
purpose: "sunlight and main key direction"
data_prerequisites: "none"
math: "direction = position - target; distance has no effect."
algorithm: "1 pick elevation 30-50 for faces. 2 azimuth 30-50 off camera. 3 keep consistent across cuts."
apis_shaders: "sunLight(az,el,color,intensity)"
integration: "light presets in look.js."
best_use: "key light of every outdoor shot"
avoid: "relying on it alone (add hemisphere fill)"
performance_cost: "low; demo frame 46 ms off, 47 ms on (540x960, CPU rendering, one sample)"
failure_modes: "flat face (front) or black face (behind)."
detection: "no shading gradient on the head."
repair: "rotate key 35 degrees off the camera axis."
validation: "one side of the face slightly darker."
fallback: "hemisphere only (flat)"
test_result: "passed; picture difference 42.78"
```

Code (part of `src/fx/light.js`):

<!-- file: src/fx/light.js part 10/25 -->
````js
// #region T45
/** Directional light = sun: parallel rays. Only the DIRECTION (position - target) matters, not the distance. */
export function sunLight(azimuthDeg, elevationDeg, color = 0xfff0dd, intensity = 2.4) {
  const a = azimuthDeg * Math.PI / 180, e = elevationDeg * Math.PI / 180;
  const l = new THREE.DirectionalLight(color, intensity);
  l.position.set(Math.sin(a) * Math.cos(e), Math.sin(e), Math.cos(a) * Math.cos(e)).multiplyScalar(10);
  return l;
}
// #endregion
````

### T46 Shadows

```yaml
meaning: "Render depth from the light and test visibility."
category: "Lighting"
purpose: "grounding objects to the floor"
data_prerequisites: "renderer.shadowMap.enabled, castShadow, receiveShadow"
math: "texel size = 2*box/mapSize (keep near 4 mm for characters)."
algorithm: "1 enable. 2 set box around the action. 3 bias. 4 mark meshes."
apis_shaders: "enableShadows(renderer,scene,light,{box,mapSize})"
integration: "light rig follows the focus point each frame."
best_use: "all 3D shots"
avoid: "2.5D cards with painted shadows"
performance_cost: "medium; demo frame 50 ms off, 84 ms on (540x960, CPU rendering, one sample)"
failure_modes: "blocky, missing or acne shadows."
detection: "stair edges; objects floating."
repair: "shrink box; raise mapSize; adjust bias."
validation: "feet have touching shadows."
fallback: "blob texture"
test_result: "passed; picture difference 3.22"
```

Code (part of `src/fx/light.js`):

<!-- file: src/fx/light.js part 12/25 -->
````js
// #region T46
/** Shadow mapping. The shadow camera box must be TIGHT around the actors or the shadow turns blocky. */
export function enableShadows(renderer, sc, light, { box = 3.2, mapSize = 2048 } = {}) {
  renderer.shadowMap.enabled = true;
  light.castShadow = true;
  light.shadow.mapSize.set(mapSize, mapSize);
  Object.assign(light.shadow.camera, { left: -box, right: box, top: box, bottom: -box, near: 0.5, far: 30 });
  light.shadow.camera.updateProjectionMatrix();
  light.shadow.bias = -0.0004; light.shadow.normalBias = 0.02;
  sc.traverse((o) => { if (o['isMesh']) { o.castShadow = o.name !== 'floor'; o.receiveShadow = true; } });
}
// #endregion
````

### T47 HDRI Skybox

```yaml
meaning: "A panorama with real brightness ratios. No downloaded HDR file is needed."
category: "Atmosphere"
purpose: "sky as both background and light source"
data_prerequisites: "float texture support (WebGL2)"
math: "sun = pow(cos,900)*40 added to the gradient."
algorithm: "1 fill Float32 data. 2 PMREM. 3 set background and environment."
apis_shaders: "hdriSky(renderer,{sun}); EquirectangularReflectionMapping"
integration: "build once per film, reuse."
best_use: "reflective objects outdoors"
avoid: "toon mode"
performance_cost: "medium; demo frame 33 ms off, 125 ms on (540x960, CPU rendering, one sample)"
failure_modes: "upside-down sky; blown reflections."
detection: "ground colour above; white spheres."
repair: "row 0 is down; lower sunPower or exposure."
validation: "chrome sphere shows sun and horizon."
fallback: "room environment plus gradient dome"
test_result: "passed; picture difference 59.99"
```

Code (part of `src/fx/atmosphere.js`):

<!-- file: src/fx/atmosphere.js part 4/21 -->
````js
// #region T47
/** A procedural HDR sky stored in a float texture: usable as background AND as light (values above 1). */
export function hdriSky(renderer, { sun = [0.3, 0.45, -0.8], w = 512, h = 256, sunPower = 40 } = {}) {
  const data = new Float32Array(w * h * 4), s = new THREE.Vector3(sun[0], sun[1], sun[2]).normalize(), d = new THREE.Vector3();
  for (let y = 0; y < h; y++) for (let x = 0; x < w; x++) {
    const phi = (x / w) * Math.PI * 2 - Math.PI, th = (y / h - 0.5) * Math.PI; // row 0 = straight down
    d.set(Math.cos(th) * Math.cos(phi), Math.sin(th), Math.cos(th) * Math.sin(phi));
    const up = Math.max(0, d.y), c = Math.max(0, d.dot(s));
    const sky = d.y > 0 ? [0.5 - 0.38 * up, 0.45 - 0.24 * up, 0.48 + 0.12 * up] : [0.16, 0.12, 0.1];
    const glow = Math.pow(c, 900) * sunPower + Math.pow(c, 12) * 0.5;
    data.set([sky[0] + glow, sky[1] + glow * 0.85, sky[2] + glow * 0.6, 1], (y * w + x) * 4);
  }
  const tex = new THREE.DataTexture(data, w, h, THREE.RGBAFormat, THREE.FloatType);
  tex.mapping = THREE.EquirectangularReflectionMapping; tex.magFilter = THREE.LinearFilter; tex.minFilter = THREE.LinearFilter; tex.needsUpdate = true;
  const pm = new THREE.PMREMGenerator(renderer), env = pm.fromEquirectangular(tex).texture;
  pm.dispose();
  return { background: tex, environment: env };
}
// #endregion
````

### T48 Exponential Fog

```yaml
meaning: "Visibility falls with distance."
category: "Atmosphere"
purpose: "cheap depth and mystery"
data_prerequisites: "background colour equal to fog colour"
math: "f = 1-exp(-(density*d)^2)."
algorithm: "1 set colour. 2 density 0.02-0.09. 3 match background."
apis_shaders: "expFog(scene,color,density); FogExp2"
integration: "per light preset."
best_use: "forests, night streets, hiding set ends"
avoid: "hiding bad geometry (forbidden)"
performance_cost: "low; demo frame 34 ms off, 39 ms on (540x960, CPU rendering, one sample)"
failure_modes: "seam at horizon; subject foggy."
detection: "visible line; low subject contrast."
repair: "same colour for both; lower density."
validation: "subject distance keeps f below 0.1."
fallback: "linear Fog"
test_result: "passed; picture difference 18.1"
```

Code (part of `src/fx/atmosphere.js`):

<!-- file: src/fx/atmosphere.js part 8/21 -->
````js
// #region T48
/** Exponential (squared) fog: factor = 1 - exp(-(density*distance)^2). Cheap depth cue. */
export function expFog(sc, color = 0x9aa8c0, density = 0.09) { sc.fog = new THREE.FogExp2(color, density); sc.background = new THREE.Color(color); }
// #endregion
````

### T49 LOD

```yaml
meaning: "Swap the mesh by camera distance."
category: "Performance"
purpose: "fewer triangles for far objects"
data_prerequisites: "2-3 versions of an asset"
math: "level by distance thresholds with 10% hysteresis."
algorithm: "1 build levels. 2 add with distances. 3 three updates during render."
apis_shaders: "makeLOD(material,radius); lod.addLevel"
integration: "asset factory returns the LOD object."
best_use: "many copies across large depth"
avoid: "hero characters, static framing (just build the right detail)"
performance_cost: "low; demo frame 65 ms off, 45 ms on (540x960, CPU rendering, one sample)"
failure_modes: "popping."
detection: "shape change visible during a dolly."
repair: "move thresholds farther; hysteresis."
validation: "triangle count drops more than 40% in the test."
fallback: "one mid-detail mesh"
test_result: "passed; picture difference 1.92; triangles 28002 -> 3362"
```

Code (part of `src/fx/terrain.js`):

<!-- file: src/fx/terrain.js part 20/21 -->
````js
// #region T49
/** Level of detail: three versions of one object; three.js picks by camera distance. */
export function makeLOD(material, radius = 0.4) {
  const lod = new THREE.LOD();
  [[4, 0], [2, 6], [0, 12]].forEach(([detail, distance]) => {
    const m = new THREE.Mesh(new THREE.IcosahedronGeometry(radius, detail), material);
    lod.addLevel(m, distance, 0.1); // 0.1 = hysteresis, stops flicker at the switch distance
  });
  return lod;
}
// #endregion
````

### T50 Frustum Culling

```yaml
meaning: "Skip draw calls the camera cannot see."
category: "Performance"
purpose: "no time spent on objects outside the frame"
data_prerequisites: "correct bounding spheres"
math: "six-plane test."
algorithm: "1 three.js does it per object. 2 split huge merged meshes so parts can be culled."
apis_shaders: "mesh.frustumCulled; visibleCount(camera,meshes)"
integration: "nothing to add."
best_use: "keep enabled everywhere"
avoid: "disable only for shader-moved geometry"
performance_cost: "low; demo frame 40 ms off, 33 ms on (540x960, CPU rendering, one sample)"
failure_modes: "object disappears at the edge."
detection: "missing instanced or skinned parts in stills."
repair: "computeBoundingSphere or frustumCulled=false for that object."
validation: "draw calls more than halved in test."
fallback: "hide whole groups per shot"
test_result: "passed; picture difference 0; draw calls 401 -> 34"
```

Code (part of `src/fx/geometry.js`):

<!-- file: src/fx/geometry.js part 10/15 -->
````js
// #region T50
/** Frustum culling: three.js skips meshes outside the view automatically (mesh.frustumCulled = true). */
export function visibleCount(camera, meshes) {
  camera.updateMatrixWorld();
  const f = new THREE.Frustum().setFromProjectionMatrix(new THREE.Matrix4().multiplyMatrices(camera.projectionMatrix, camera.matrixWorldInverse));
  return meshes.filter((m) => { m.updateMatrixWorld(); return f.intersectsObject(m); }).length;
}
// #endregion
````

### T51 Tone Mapping

```yaml
meaning: "The family of curves that compress brightness."
category: "Post"
purpose: "mapping HDR light to screen consistently"
data_prerequisites: "decision in the visual bible"
math: "none | Reinhard x/(1+x) | ACES | Neutral."
algorithm: "1 choose. 2 set. 3 adjust exposure, not light intensities, for overall brightness."
apis_shaders: "setToneMapping(renderer,name,exposure)"
integration: "look.js."
best_use: "always"
avoid: "switching operators between shots"
performance_cost: "low; demo frame 49 ms off, 57 ms on (540x960, CPU rendering, one sample)"
failure_modes: "clipped whites; colour shift between shots."
detection: "flat white patches; different skin tone across a cut."
repair: "keep one operator; lower exposure."
validation: "unknown names throw."
fallback: "none"
test_result: "passed; picture difference 7.01"
```

Code (part of `src/fx/post.js`):

<!-- file: src/fx/post.js part 6/13 -->
````js
// #region T51
/** Tone mapping = squeezing HDR light into 0..1. Choose ONE operator per film and keep it. */
export const TONE = { none: THREE.NoToneMapping, reinhard: THREE.ReinhardToneMapping, aces: THREE.ACESFilmicToneMapping, neutral: THREE.NeutralToneMapping };
export function setToneMapping(renderer, name, exposure = 1) {
  if (!(name in TONE)) throw new Error(`Unknown tone mapping "${name}". Valid: ${Object.keys(TONE).join(', ')}`);
  renderer.toneMapping = TONE[name]; renderer.toneMappingExposure = exposure;
}
// #endregion
````

### T52 Albedo

```yaml
meaning: "Reflectance only; light comes from lights."
category: "Materials"
purpose: "the true colour of a surface"
data_prerequisites: "UVs"
math: "outgoing = albedo*irradiance."
algorithm: "1 generate. 2 keep values 0.05-0.85. 3 mark sRGB."
apis_shaders: "albedoMap(); material.map with SRGBColorSpace"
integration: "seeded generator, cached."
best_use: "all textured surfaces"
avoid: "baking shadows into it"
performance_cost: "low; demo frame 37 ms off, 48 ms on (540x960, CPU rendering, one sample)"
failure_modes: "double shading; black or neon."
detection: "dark patches unaffected by light; values clipping."
repair: "remove painted shade; set colour space."
validation: "under flat light it looks like paint swatches."
fallback: "material.color"
test_result: "passed; picture difference 22.21"
```

Code (part of `src/fx/materials.js`):

<!-- file: src/fx/materials.js part 2/27 -->
````js
// #region T52
/** Albedo = the pure surface colour: NO shadows or highlights painted into it. Stored as sRGB. */
export function albedoMap(size = 256, repeat = 1) {
  return dataTexture(size, (u, v) => { const b = brick(u, v); return b.solid > 0.5 ? [0.55 + b.tone * 0.25, 0.24 + b.tone * 0.1, 0.17] : [0.72, 0.69, 0.63]; }, { srgb: true, repeat });
}
// #endregion
````

### T53 Diffuse

```yaml
meaning: "Brightness by angle to the light only."
category: "Materials"
purpose: "matte surfaces"
data_prerequisites: "normals"
math: "max(0, N.L)."
algorithm: "built into MeshLambertMaterial."
apis_shaders: "diffuseMaterial(color); lambert(n,l)"
integration: "background props."
best_use: "cheap distant objects, cloth, paper style"
avoid: "wet, metal or glossy things"
performance_cost: "low; demo frame 39 ms off, 45 ms on (540x960, CPU rendering, one sample)"
failure_modes: "black (no light); faceted look."
detection: "black mesh; hard face edges."
repair: "add lights; computeVertexNormals."
validation: "cos 60 degrees gives 0.5."
fallback: "MeshStandardMaterial roughness 1"
test_result: "passed; picture difference 16.33; cos60 = 0.5"
```

Code (part of `src/fx/materials.js`):

<!-- file: src/fx/materials.js part 14/27 -->
````js
// #region T53
/** Diffuse (Lambert): brightness = cos(angle between surface normal and light). Matte, view independent. */
export const lambert = (normal, toLight) => Math.max(0, normal.dot(toLight));
export const diffuseMaterial = (color) => new THREE.MeshLambertMaterial({ color });
// #endregion
````

### T54 Roughness

```yaml
meaning: "Microscopic surface unevenness."
category: "Materials"
purpose: "control of highlight sharpness"
data_prerequisites: "lights or environment"
math: "GGX alpha = roughness^2."
algorithm: "1 choose from the table. 2 keep consistent per material type."
apis_shaders: "roughnessMaterial(color,r)"
integration: "material factory cache."
best_use: "every PBR material: skin 0.6, cloth 0.85, plastic 0.35, glass 0.05"
avoid: "roughness 0 (flickering pinpoint)"
performance_cost: "low; demo frame 44 ms off, 42 ms on (540x960, CPU rendering, one sample)"
failure_modes: "plastic-looking skin."
detection: "sharp dot on cheeks."
repair: "raise to 0.6-0.7."
validation: "highlight size grows with the value."
fallback: "Lambert"
test_result: "passed; picture difference 0.56"
```

Code (part of `src/fx/materials.js`):

<!-- file: src/fx/materials.js part 16/27 -->
````js
// #region T54
/** Roughness 0 = mirror-sharp highlight, 1 = no visible highlight. */
export const roughnessMaterial = (color, roughness) => new THREE.MeshStandardMaterial({ color, roughness, metalness: 0 });
// #endregion
````

### T55 Metallic

```yaml
meaning: "Metals reflect their surroundings tinted by their colour."
category: "Materials"
purpose: "gold, steel, chrome"
data_prerequisites: "scene.environment (mandatory)"
math: "F0 = base colour."
algorithm: "1 environment. 2 metalness 1. 3 roughness 0.2-0.45."
apis_shaders: "metalMaterial(color,roughness)"
integration: "room IBL."
best_use: "real metals only"
avoid: "values between 0 and 1; scenes without environment"
performance_cost: "low; demo frame 129 ms off, 115 ms on (540x960, CPU rendering, one sample)"
failure_modes: "black metal."
detection: "dark silhouette object."
repair: "assign environment."
validation: "reflection visible and tinted."
fallback: "glossy dielectric with warm colour"
test_result: "passed; picture difference 12.15"
```

Code (part of `src/fx/materials.js`):

<!-- file: src/fx/materials.js part 18/27 -->
````js
// #region T55
/** Metallic: 0 or 1 (almost never between). Metals tint their reflections and NEED an environment map. */
export const metalMaterial = (color = 0xd9a441, roughness = 0.25) => new THREE.MeshStandardMaterial({ color, metalness: 1, roughness });
// #endregion
````

### T56 UV Mapping

```yaml
meaning: "Each vertex stores a 2D texture coordinate."
category: "Geometry"
purpose: "textures at equal size without stretching"
data_prerequisites: "non-indexed geometry"
math: "drop the dominant normal axis."
algorithm: "1 toNonIndexed. 2 pick axis per vertex. 3 write uv attribute."
apis_shaders: "boxUV(geometry,scale)"
integration: "call once after building the geometry."
best_use: "boxes, walls, extrusions"
avoid: "organic shapes (use loft UVs)"
performance_cost: "low; demo frame 45 ms off, 40 ms on (540x960, CPU rendering, one sample)"
failure_modes: "stretched bricks; seams."
detection: "long smears on side faces."
repair: "apply boxUV; same scale on all modules."
validation: "brick size equal on two faces."
fallback: "solid colour"
test_result: "passed; picture difference 11.43"
```

Code (part of `src/fx/materials.js`):

<!-- file: src/fx/materials.js part 12/27 -->
````js
// #region T56
/** UV mapping: each vertex stores where it sits on the texture. Box projection gives equal texel size on all faces. */
export function boxUV(geometry, scale = 1) {
  const g = geometry.index ? geometry.toNonIndexed() : geometry.clone(), p = g.attributes.position, n = g.attributes.normal;
  const uv = new Float32Array(p.count * 2);
  for (let i = 0; i < p.count; i++) {
    const ax = Math.abs(n.getX(i)), ay = Math.abs(n.getY(i)), az = Math.abs(n.getZ(i));
    const [a, b] = ax > ay && ax > az ? [p.getZ(i), p.getY(i)] : ay > az ? [p.getX(i), p.getZ(i)] : [p.getX(i), p.getY(i)];
    uv[i * 2] = a * scale; uv[i * 2 + 1] = b * scale;
  }
  g.setAttribute('uv', new THREE.BufferAttribute(uv, 2));
  return g;
}
// #endregion
````

### T57 Screen Space Reflections

```yaml
meaning: "Reuse the picture to build the mirror image."
category: "Post"
purpose: "reflections on wet floors from what is on screen"
data_prerequisites: "colour and depth targets, floor at y=0"
math: "r = reflect(view, n); step 0.07; hit when scene depth is in front within 0.35."
algorithm: "1 detect floor pixel. 2 march. 3 blend hit colour fading with distance."
apis_shaders: "SSR_FRAG; proj, invProj, view, camWorld uniforms"
integration: "post pass."
best_use: "wet street with visible objects above"
avoid: "objects off screen or hidden (cannot be reflected)"
performance_cost: "medium; demo frame 62 ms off, 180 ms on (540x960, CPU rendering, one sample)"
failure_modes: "streaks, holes, stair steps."
detection: "broken reflections at screen edges."
repair: "fade by distance; thicker hit window; use planar."
validation: "reflection aligned under objects."
fallback: "planar reflection (T26)"
test_result: "passed; picture difference 5.06"
```

Code (part of `src/fx/materials.js`):

<!-- file: src/fx/materials.js part 26/27 -->
````js
// #region T57
/** Screen-space reflections: march the reflected ray through the depth buffer (flat floor at y=0). */
export const SSR_FRAG = `
uniform sampler2D tColor; uniform float amount; uniform mat4 proj, invProj, view, camWorld;
${TO_SCREEN}
${LINEAR_DEPTH}
vec3 viewPos(vec2 uv){ float d = texture2D(tDepth, uv).x; vec4 p = invProj*vec4(uv*2.0-1.0, d*2.0-1.0, 1.0); return p.xyz/p.w; }
void main(){
  vec3 col = texture2D(tColor, vUv).rgb; vec3 p = viewPos(vUv); vec3 world = (camWorld*vec4(p,1.0)).xyz;
  if (abs(world.y) < 0.02 && amount > 0.0) {                    // this pixel is the floor
    vec3 n = normalize((view*vec4(0.0,1.0,0.0,0.0)).xyz), r = reflect(normalize(p), n);
    vec3 q = p;
    for (int i = 0; i < 80; i++) {
      q += r * 0.07; vec4 c = proj*vec4(q,1.0); vec2 uv = c.xy/c.w*0.5+0.5;
      if (uv.x < 0.0 || uv.x > 1.0 || uv.y < 0.0 || uv.y > 1.0) break;
      float diff = viewPos(uv).z - q.z;                          // >0 : the scene is in front of the ray
      if (diff > 0.0 && diff < 0.35) { col = mix(col, texture2D(tColor, uv).rgb, amount * (1.0 - float(i)/80.0)); break; }
    }
  }
  gl_FragColor = vec4(toSRGB(aces(col)), 1.0);
}`;
// #endregion
````

### T58 Motion Blur

```yaml
meaning: "A camera shutter stays open for a short time."
category: "Post"
purpose: "natural smear on fast movement"
data_prerequisites: "a PURE drawAt(t)"
math: "mean of n samples over [t-s/2, t+s/2]."
algorithm: "1 clear sum. 2 render each sub-time. 3 add with weight 1/n. 4 tone map once."
apis_shaders: "motionBlur(renderer,drawAt,w,h,t,{samples,shutter})"
integration: "only for chosen time ranges."
best_use: "whip pans, punches, fast vehicles"
avoid: "whole film (cost = samples x), readable text"
performance_cost: "high; demo frame 93 ms off, 361 ms on (540x960, CPU rendering, one sample)"
failure_modes: "ghost copies; darkened image."
detection: "separate duplicates; brightness changes when enabled."
repair: "more samples or shorter shutter; additive weight applied once."
validation: "mean brightness unchanged within 3 levels."
fallback: "stretch the object along velocity"
test_result: "passed; picture difference 1.66; brightness unchanged by blur (difference 0.91)"
```

Code (part of `src/fx/post.js`):

<!-- file: src/fx/post.js part 10/13 -->
````js
// #region T58
/** Motion blur by accumulation: average N renders spread over the shutter time. drawAt(t) must be PURE. */
export function motionBlur(renderer, drawAt, w, h, t, { samples = 8, shutter = 1 / 60 } = {}) {
  const frame = new THREE.WebGLRenderTarget(w, h, { type: THREE.HalfFloatType });
  const sum = new THREE.WebGLRenderTarget(w, h, { type: THREE.HalfFloatType });
  const add = quad('uniform sampler2D tColor; uniform float weight; void main(){ gl_FragColor = vec4(texture2D(tColor, vUv).rgb*weight, 1.0); }',
    { tColor: { value: frame.texture }, weight: { value: 1 / samples } });
  add.material.blending = THREE.AdditiveBlending; add.material.transparent = true;
  renderer.setRenderTarget(sum); renderer.setClearColor(0x000000, 0); renderer.clear();
  for (let i = 0; i < samples; i++) {
    drawAt(t + (i / Math.max(1, samples - 1) - 0.5) * shutter, frame);
    renderer.autoClear = false; add.render(renderer, sum); renderer.autoClear = true;
  }
  const out = quad(`uniform sampler2D tColor;\n${TO_SCREEN}\nvoid main(){ gl_FragColor = vec4(toSRGB(aces(texture2D(tColor, vUv).rgb)), 1.0); }`, { tColor: { value: sum.texture } });
  out.render(renderer);
  renderer.setClearColor(0x000000, 1);
  frame.dispose(); sum.dispose(); add.material.dispose(); out.material.dispose();
}
// #endregion
````

### T59 Depth of Field

```yaml
meaning: "Only the focus distance is sharp."
category: "Camera"
purpose: "directs the eye to the subject"
data_prerequisites: "depth texture"
math: "coc = |z-focus|/z * aperture."
algorithm: "1 render with depth. 2 half-size blur. 3 mix by coc."
apis_shaders: "DOF_FRAG; look.js makeLens (camera.dof in a film)"
integration: "camera:{dof:0.5}; focus follows the subject distance."
best_use: "close-ups and over-the-shoulder"
avoid: "wide establishing shots; every shot (doubles cost)"
performance_cost: "low; demo frame 709 ms off, 716 ms on (540x960, CPU rendering, one sample)"
failure_modes: "subject soft; halo at edges."
detection: "eyes blurry; sharp ring around head."
repair: "check focus target; lower dof to 0.3-0.6."
validation: "eyes sharp, background soft."
fallback: "fog or darker background"
test_result: "passed; picture difference 2.89"
```

Code (part of `src/fx/post.js`):

<!-- file: src/fx/post.js part 12/13 -->
````js
// #region T59
/** Depth of field: blur grows with distance from the focus plane (circle of confusion). */
export const DOF_FRAG = `
uniform sampler2D tColor; uniform vec2 res; uniform float focus, aperture, maxPx;
${TO_SCREEN}
${LINEAR_DEPTH}
float coc(vec2 uv){ float z = viewZ(uv); return clamp(abs(z - focus) / z * aperture, 0.0, 1.0) * maxPx; }
void main(){
  float r = coc(vUv); vec3 sum = texture2D(tColor, vUv).rgb; float n = 1.0;
  for (int i = 0; i < 64; i++) {
    float a = float(i) * 2.39996, d = sqrt((float(i) + 0.5) / 64.0) * r;
    vec2 p = vUv + vec2(cos(a), sin(a)) * d / res;
    float w = smoothstep(d * 0.5, d, coc(p) + 0.5);        // sharp foreground must not bleed
    sum += texture2D(tColor, p).rgb * w; n += w;
  }
  gl_FragColor = vec4(toSRGB(aces(sum / n)), 1.0);
}`;
// #endregion
````

### T60 Procedural Noise

```yaml
meaning: "Smooth randomness that is the same every time."
category: "Procedural"
purpose: "natural variation for any parameter"
data_prerequisites: "seed"
math: "sum of amplitude 0.5^i at frequency 2^i, normalised."
algorithm: "1 hash lattice corners. 2 smoothstep interpolate. 3 add octaves."
apis_shaders: "noise2(x,y,seed); fbm(x,y,octaves,seed)"
integration: "core.js noise2/fbm2."
best_use: "terrain, wear, handheld camera, idle motion"
avoid: "hiding weak geometry"
performance_cost: "low; demo frame 59 ms off, 67 ms on (540x960, CPU rendering, one sample)"
failure_modes: "visible grid; flicker."
detection: "blocky patches; values jumping per frame."
repair: "more octaves and rotate coordinates; slow the time scale."
validation: "same input gives same output."
fallback: "two sines"
test_result: "passed; picture difference 11.84; same seed -> same value"
```

Code (part of `src/fx/terrain.js`):

<!-- file: src/fx/terrain.js part 2/21 -->
````js
// #region T60
/** Value noise in [0,1], seeded, smooth. */
export function noise2(x, y, seed = 0) {
  const h = (i, j) => { let n = (i * 374761393 + j * 668265263 + seed * 1442695041) | 0; n = Math.imul(n ^ (n >>> 13), 1274126177); return ((n ^ (n >>> 16)) >>> 0) / 4294967295; };
  const i = Math.floor(x), j = Math.floor(y), fx = x - i, fy = y - j, u = fx * fx * (3 - 2 * fx), v = fy * fy * (3 - 2 * fy);
  const a = h(i, j), b = h(i + 1, j), c = h(i, j + 1), d = h(i + 1, j + 1);
  return a + (b - a) * u + (c - a) * v + (a - b - c + d) * u * v;
}
/** Fractal Brownian motion: sum of octaves, each twice the frequency and half the strength. Returns about [0,1]. */
export function fbm(x, y, octaves = 5, seed = 0) {
  let s = 0, a = 0.5, f = 1, norm = 0;
  for (let o = 0; o < octaves; o++) { s += a * noise2(x * f, y * f, seed + o); norm += a; f *= 2; a *= 0.5; }
  return s / norm;
}
// #endregion
````

### T61 Parallax Mapping

```yaml
meaning: "Shift texture lookup according to view direction and depth."
category: "Materials"
purpose: "deep-looking relief on a flat face"
data_prerequisites: "plane with UVs, camera at an angle"
math: "step = v.xy/v.z*depth/32."
algorithm: "1 local view vector. 2 march until below the surface. 3 sample."
apis_shaders: "parallaxMaterial(map,heightTex,depth)"
integration: "ShaderMaterial (unlit here; multiply your own lighting)."
best_use: "walls and floors seen obliquely"
avoid: "silhouettes, curved meshes, very grazing views"
performance_cost: "low; demo frame 109 ms off, 103 ms on (540x960, CPU rendering, one sample)"
failure_modes: "layered slicing at grazing angles."
detection: "stair bands."
repair: "less depth; more steps."
validation: "bricks occlude mortar differently from two angles."
fallback: "normal map"
test_result: "passed; picture difference 5.1"
```

Code (part of `src/fx/materials.js`):

<!-- file: src/fx/materials.js part 20/27 -->
````js
// #region T61
/** Parallax occlusion mapping: march the view ray into a height texture so a FLAT face looks deep. */
export function parallaxMaterial(map, heightTex, depth = 0.06) {
  return new THREE.ShaderMaterial({
    uniforms: { map: { value: map }, hmap: { value: heightTex }, depth: { value: depth } },
    vertexShader: 'varying vec2 vUv; varying vec3 vView; void main(){ vUv = uv; vec3 camLocal = (inverse(modelMatrix)*vec4(cameraPosition,1.0)).xyz; vView = camLocal - position; gl_Position = projectionMatrix*modelViewMatrix*vec4(position,1.0); }',
    fragmentShader: `uniform sampler2D map, hmap; uniform float depth; varying vec2 vUv; varying vec3 vView;
      ${TO_SCREEN}
      void main(){
        vec3 v = normalize(vView);                         // tangent space of a PlaneGeometry: x=U, y=V, z=out
        vec2 step = v.xy / max(v.z, 0.15) * depth / 32.0 / 2.0; vec2 uv = vUv; float d = 0.0;
        for (int i = 0; i < 32; i++) { if (d >= 1.0 - texture2D(hmap, uv).r) break; uv -= step; d += 1.0/32.0; }
        float h = texture2D(hmap, uv).r;
        vec3 c = texture2D(map, uv).rgb * (0.45 + 0.55 * h);
        gl_FragColor = vec4(toSRGB(c), 1.0);
      }`,
  });
}
// #endregion
````

### T62 Ray Tracing

```yaml
meaning: "Follow rays from the camera and bounce them."
category: "Rendering"
purpose: "exact reflections and shadows for a hero still"
data_prerequisites: "scene described by maths, not meshes"
math: "ray-sphere quadratic; reflect(d,n); 3 bounces."
algorithm: "1 primary ray. 2 nearest hit. 3 shadow ray. 4 reflect and repeat."
apis_shaders: "RAYTRACE_FRAG; quad()"
integration: "full-screen pass as its own shot."
best_use: "an orb, marbles, a logo moment"
avoid: "characters and sets (no triangle tracer here)"
performance_cost: "low; demo frame 35 ms off, 30 ms on (540x960, CPU rendering, one sample)"
failure_modes: "black speckles."
detection: "dotted surfaces."
repair: "offset the new origin along the normal by 0.002."
validation: "mirror sphere shows the other spheres."
fallback: "environment map reflections"
test_result: "passed; picture difference 4.66"
```

Code (part of `src/fx/light.js`):

<!-- file: src/fx/light.js part 20/25 -->
````js
// #region T62
/** Ray tracing in a fragment shader (analytic spheres + floor, shadows, one mirror bounce). A still or a hero prop. */
export const RAYTRACE_FRAG = `
uniform float bounces; uniform vec2 res;
${TO_SCREEN}
vec4 S[3]; vec3 C[3];
float hitS(vec3 o, vec3 d, vec4 s){ vec3 v = o - s.xyz; float b = dot(v,d), c = dot(v,v) - s.w*s.w, h = b*b - c; if (h < 0.0) return -1.0; return -b - sqrt(h); }
int trace(vec3 o, vec3 d, out float t){ t = 1e9; int id = -1;
  for (int i = 0; i < 3; i++) { float x = hitS(o,d,S[i]); if (x > 1e-3 && x < t) { t = x; id = i; } }
  if (d.y < 0.0) { float x = -o.y / d.y; if (x > 1e-3 && x < t) { t = x; id = 3; } }
  return id; }
void main(){
  S[0]=vec4(0.0,0.8,0.0,0.8); S[1]=vec4(-1.3,0.45,0.9,0.45); S[2]=vec4(1.2,0.5,0.7,0.5);
  C[0]=vec3(0.75); C[1]=vec3(0.8,0.2,0.15); C[2]=vec3(0.15,0.35,0.8);
  vec2 p = (vUv - 0.5) * vec2(res.x/res.y, 1.0);
  vec3 o = vec3(0.0, 1.6, 5.5), d = normalize(vec3(p.x, p.y - 0.12, -1.25)), light = normalize(vec3(0.6,0.8,0.4));
  vec3 col = vec3(0.0); float keep = 1.0;
  for (int b = 0; b < 3; b++) {
    if (float(b) > bounces) break;
    float t; int id = trace(o,d,t);
    if (id < 0) { col += keep * mix(vec3(0.55,0.65,0.85), vec3(0.15,0.25,0.5), max(d.y,0.0)); break; }
    vec3 q = o + d*t, n = id == 3 ? vec3(0,1,0) : normalize(q - S[id].xyz);
    vec3 alb = id == 3 ? vec3(mod(floor(q.x)+floor(q.z), 2.0) < 1.0 ? 0.55 : 0.2) : C[id];
    float ts; float lit = trace(q + n*2e-3, light, ts) < 0 ? 1.0 : 0.0;
    float mirror = (id == 0 && float(b) < bounces) ? 0.6 : 0.0;
    col += keep * (1.0 - mirror) * alb * (0.18 + max(dot(n,light),0.0) * lit * 1.4);
    keep *= mirror; if (keep < 0.01) break;
    o = q + n*2e-3; d = reflect(d, n);
  }
  gl_FragColor = vec4(toSRGB(aces(col)), 1.0);
}`;
// #endregion
````

### T63 Global Illumination

```yaml
meaning: "Light reflected from one surface lights another. This is an approximation, not a solver."
category: "Lighting"
purpose: "coloured bounce light"
data_prerequisites: "knowledge of the big surfaces"
math: "inverse-square point lights with the surface colour."
algorithm: "1 find surfaces. 2 place light 0.1 m off them. 3 low intensity."
apis_shaders: "bounceLights(scene,surfaces)"
integration: "in the set builder, maximum 3."
best_use: "red carpet, green wall, orange sand"
avoid: "claiming true global illumination; many lights (cost)"
performance_cost: "low; demo frame 36 ms off, 55 ms on (540x960, CPU rendering, one sample)"
failure_modes: "hotspot on the source surface."
detection: "bright circle on the floor."
repair: "move farther off, lower strength."
validation: "nearby object takes the surface colour."
fallback: "hemisphere ground colour"
test_result: "passed; picture difference 3.79"
```

Code (part of `src/fx/light.js`):

<!-- file: src/fx/light.js part 22/25 -->
````js
// #region T63
/** Global illumination, cheap form: one coloured "bounce" light per large lit surface. */
export function bounceLights(sc, surfaces) {
  for (const { position, color, strength = 1.2 } of surfaces) {
    const l = new THREE.PointLight(color, strength, 3.5, 2);
    l.position.copy(position); l.name = 'bounce';
    sc.add(l);
  }
}
// #endregion
````

### T64 Mie Scattering

```yaml
meaning: "Larger particles scatter mostly forward."
category: "Atmosphere"
purpose: "haze glow around sun and lamps"
data_prerequisites: "light position"
math: "(1-g^2)/(4pi(1+g^2-2g cos)^1.5), g about 0.76."
algorithm: "1 card at the light. 2 map radius to angle. 3 additive."
apis_shaders: "miePhase(cos,g); mieHalo(pos,color,size,g,gain)"
integration: "child of the lamp asset."
best_use: "night lamps, hazy sun"
avoid: "clear dry daylight interiors"
performance_cost: "low; demo frame 26 ms off, 42 ms on (540x960, CPU rendering, one sample)"
failure_modes: "visible square; face washed out."
detection: "straight edges; low contrast."
repair: "fade to 0 at the rim (included); lower gain."
validation: "forward > side > back."
fallback: "additive sprite"
test_result: "passed; picture difference 11.07; forward > side > back"
```

Code (part of `src/fx/atmosphere.js`):

<!-- file: src/fx/atmosphere.js part 18/21 -->
````js
// #region T64
/** Mie scattering: the forward-scattering halo of haze. Henyey-Greenstein phase function. */
export function miePhase(cosTheta, g = 0.76) { return (1 - g * g) / (4 * Math.PI * Math.pow(1 + g * g - 2 * g * cosTheta, 1.5)); }
/** A glow card around a lamp or the sun, shaped by the Mie phase function. */
export function mieHalo(position, color = 0xffe2b0, size = 3, g = 0.8, gain = 0.9) {
  const m = new THREE.ShaderMaterial({
    transparent: true, depthWrite: false, blending: THREE.AdditiveBlending,
    uniforms: { col: { value: new THREE.Color(color) }, g: { value: g }, gain: { value: gain } },
    vertexShader: 'varying vec2 vUv; void main(){ vUv = uv; vec4 mv = modelViewMatrix*vec4(0.0,0.0,0.0,1.0); mv.xy += position.xy; gl_Position = projectionMatrix*mv; }',
    fragmentShader: `varying vec2 vUv; uniform vec3 col; uniform float g, gain;
      void main(){ float r = length(vUv - 0.5) * 2.0; float c = cos(r * 1.5708);
        float phase = (1.0 - g*g) / pow(1.0 + g*g - 2.0*g*c, 1.5);
        float peak = (1.0 - g*g) / pow(1.0 - g, 3.0);
        gl_FragColor = vec4(col * gain * phase / peak * smoothstep(1.0, 0.6, r), 1.0); }`,
  });
  const card = new THREE.Mesh(new THREE.PlaneGeometry(size, size), m); card.position.copy(position); card.frustumCulled = false;
  return card;
}
// #endregion
````

### T65 Thermal Erosion

```yaml
meaning: "Loose rock slides until the slope is stable."
category: "Terrain"
purpose: "scree slopes and softened cliffs"
data_prerequisites: "height grid"
math: "if dh > talus move rate*(max-talus)/2 split by difference."
algorithm: "1 compute moves into a buffer. 2 apply. 3 repeat."
apis_shaders: "thermalErosion(h,n,{iterations,talus,rate})"
integration: "at set build."
best_use: "after or instead of hydraulic erosion"
avoid: "sharp stylised peaks"
performance_cost: "low; demo frame 75 ms off, 72 ms on (540x960, CPU rendering, one sample)"
failure_modes: "mushy terrain."
detection: "all detail gone."
repair: "fewer iterations, larger talus."
validation: "excess steepness decreases and mass is conserved."
fallback: "blur the height array"
test_result: "passed; picture difference 7.63; steepness 118.5 -> 24.7"
```

Code (part of `src/fx/terrain.js`):

<!-- file: src/fx/terrain.js part 6/21 -->
````js
// #region T65
/** Thermal erosion (in place): material slides down wherever the slope is steeper than the talus angle. */
export function thermalErosion(h, n, { iterations = 40, talus = 0.035, rate = 0.5 } = {}) {
  const move = new Float32Array(h.length);
  for (let it = 0; it < iterations; it++) {
    move.fill(0);
    for (let y = 1; y < n - 1; y++) for (let x = 1; x < n - 1; x++) {
      const k = y * n + x;
      let max = 0, total = 0; const lower = [];
      for (const q of [k - 1, k + 1, k - n, k + n]) { const d = h[k] - h[q]; if (d > talus) { lower.push(q, d); total += d; max = Math.max(max, d); } }
      if (!total) continue;
      const amount = rate * (max - talus) * 0.5;
      move[k] -= amount;
      for (let i = 0; i < lower.length; i += 2) move[lower[i]] += amount * lower[i + 1] / total;
    }
    for (let k = 0; k < h.length; k++) h[k] += move[k];
  }
  return h;
}
// #endregion
````

### T66 Subdivision Surface

```yaml
meaning: "Each step makes 4 triangles from 1 and averages positions."
category: "Geometry"
purpose: "smooth organic shapes from a coarse cage"
data_prerequisites: "closed manifold triangle mesh"
math: "vertex = (1-n b)v + b sum(neighbours); edge = 3/8(a+b)+1/8(c+d)."
algorithm: "1 weld. 2 adjacency. 3 move old vertices. 4 add edge vertices. 5 reindex."
apis_shaders: "loopSubdivide(geometry)"
integration: "before adding UVs."
best_use: "props, rocks, soft furniture"
avoid: "hard-edged objects, skinned meshes (weights are lost)"
performance_cost: "low; demo frame 36 ms off, 33 ms on (540x960, CPU rendering, one sample)"
failure_modes: "shrunken shape; cracks."
detection: "size much smaller; holes."
repair: "start with more cage geometry; weld tolerance."
validation: "12 triangles become 48."
fallback: "loft with more segments"
test_result: "passed; picture difference 15.39; 12 -> 48 triangles"
```

Code (part of `src/fx/terrain.js`):

<!-- file: src/fx/terrain.js part 18/21 -->
````js
// #region T66
/** Loop subdivision for closed triangle meshes: more triangles AND a smoother shape. */
export function loopSubdivide(geometry) {
  const g = geometry.index ? geometry.toNonIndexed() : geometry, src = g.attributes.position.array;
  const verts = [], map = new Map(), faces = [];
  const weld = (i) => {
    const k = `${src[i].toFixed(5)},${src[i + 1].toFixed(5)},${src[i + 2].toFixed(5)}`;
    if (!map.has(k)) { map.set(k, verts.length); verts.push(new THREE.Vector3(src[i], src[i + 1], src[i + 2])); }
    return map.get(k);
  };
  for (let i = 0; i < src.length; i += 9) { const f = [weld(i), weld(i + 3), weld(i + 6)]; if (f[0] !== f[1] && f[1] !== f[2] && f[2] !== f[0]) faces.push(f); }
  const edges = new Map(), near = verts.map(() => new Set());
  const key = (a, b) => (a < b ? a + '_' + b : b + '_' + a);
  for (const f of faces) for (let e = 0; e < 3; e++) {
    const a = f[e], b = f[(e + 1) % 3], c = f[(e + 2) % 3], k = key(a, b);
    if (!edges.has(k)) edges.set(k, { a, b, opp: [] });
    edges.get(k).opp.push(c); near[a].add(b); near[b].add(a);
  }
  const moved = verts.map((v, i) => {
    const n = near[i].size, beta = n === 3 ? 3 / 16 : 3 / (8 * n), out = v.clone().multiplyScalar(1 - n * beta);
    for (const j of near[i]) out.addScaledVector(verts[j], beta);
    return out;
  });
  for (const e of edges.values()) {
    const p = verts[e.a].clone().add(verts[e.b]);
    if (e.opp.length === 2) p.multiplyScalar(3 / 8).addScaledVector(verts[e.opp[0]], 1 / 8).addScaledVector(verts[e.opp[1]], 1 / 8);
    else p.multiplyScalar(0.5);
    e.id = moved.length; moved.push(p);
  }
  const idx = [];
  for (const [a, b, c] of faces) {
    const ab = edges.get(key(a, b)).id, bc = edges.get(key(b, c)).id, ca = edges.get(key(c, a)).id;
    idx.push(a, ab, ca, ab, b, bc, ca, bc, c, ab, bc, ca);
  }
  const out = new THREE.BufferGeometry();
  out.setFromPoints(moved); out.setIndex(idx); out.computeVertexNormals();
  return out;
}
// #endregion
````

### T67 Displacement Mapping

```yaml
meaning: "Geometry actually moves."
category: "Geometry"
purpose: "real relief that changes the outline"
data_prerequisites: "dense mesh, smooth normals"
math: "p' = p + n*h(p)*s."
algorithm: "1 clone. 2 offset. 3 recompute normals."
apis_shaders: "displace(geometry,heightFn,strength)"
integration: "once at asset build, seeded."
best_use: "rocks, planets, bark"
avoid: "thin parts; coarse meshes"
performance_cost: "low; demo frame 82 ms off, 92 ms on (540x960, CPU rendering, one sample)"
failure_modes: "torn seams; self-intersection."
detection: "split along UV seam; spikes."
repair: "use a function of position (not UV); lower strength."
validation: "silhouette differs from the sphere."
fallback: "normal map"
test_result: "passed; picture difference 13.3"
```

Code (part of `src/fx/terrain.js`):

<!-- file: src/fx/terrain.js part 14/21 -->
````js
// #region T67
/** Displacement: move real vertices along their normals by a height function (changes the silhouette). */
export function displace(geometry, heightFn, strength) {
  const g = geometry.clone(), p = g.attributes.position, n = g.attributes.normal, v = new THREE.Vector3();
  for (let i = 0; i < p.count; i++) {
    v.fromBufferAttribute(p, i);
    const d = heightFn(v) * strength;
    p.setXYZ(i, v.x + n.getX(i) * d, v.y + n.getY(i) * d, v.z + n.getZ(i) * d);
  }
  g.computeVertexNormals();
  return g;
}
// #endregion
````

### T68 Tessellation

```yaml
meaning: "Split each triangle into four without smoothing."
category: "Geometry"
purpose: "add vertices where deformation or displacement needs them"
data_prerequisites: "triangle mesh"
math: "triangles = base*4^times."
algorithm: "1 midpoints. 2 four triangles. 3 repeat."
apis_shaders: "tessellate(geometry,times)"
integration: "then displace."
best_use: "before displacement or bending"
avoid: "times > 4 (4^times growth)"
performance_cost: "medium; demo frame 35 ms off, 72 ms on (540x960, CPU rendering, one sample)"
failure_modes: "memory spike; faceted normals."
detection: "slow build; flat shading."
repair: "fewer passes; recompute or weld normals."
validation: "12 triangles become 192 after two passes."
fallback: "build with more segments"
test_result: "passed; picture difference 9.83; 12 -> 192 triangles"
```

Code (part of `src/fx/terrain.js`):

<!-- file: src/fx/terrain.js part 16/21 -->
````js
// #region T68
/** CPU tessellation: split every triangle into 4, `times` times. WebGL2 has no tessellation shader stage. */
export function tessellate(geometry, times = 1) {
  let g = geometry.index ? geometry.toNonIndexed() : geometry.clone();
  for (let t = 0; t < times; t++) {
    const src = g.attributes.position.array, out = [];
    for (let i = 0; i < src.length; i += 9) {
      const a = src.slice(i, i + 3), b = src.slice(i + 3, i + 6), c = src.slice(i + 6, i + 9);
      const mid = (p, q) => [(p[0] + q[0]) / 2, (p[1] + q[1]) / 2, (p[2] + q[2]) / 2];
      const ab = mid(a, b), bc = mid(b, c), ca = mid(c, a);
      for (const tri of [[a, ab, ca], [ab, b, bc], [ca, bc, c], [ab, bc, ca]]) for (const v of tri) out.push(v[0], v[1], v[2]);
    }
    g = new THREE.BufferGeometry(); g.setAttribute('position', new THREE.Float32BufferAttribute(out, 3)); g.computeVertexNormals();
  }
  return g;
}
// #endregion
````

### T69 Particle System

```yaml
meaning: "One source that spawns short-lived particles."
category: "Particles"
purpose: "sparks, puffs, bubbles"
data_prerequisites: "origin and time"
math: "age = (t-phase) mod life; p = o + v a + 0.5 g a^2."
algorithm: "1 seeded phase and velocity. 2 evaluate per frame. 3 size and opacity by age."
apis_shaders: "emitter({count,life,velocity,spread,gravity,start,stop})"
integration: "set.update(t)."
best_use: "any small burst or stream"
avoid: "more than about 1000 sprites (use T29)"
performance_cost: "low; demo frame 36 ms off, 38 ms on (540x960, CPU rendering, one sample)"
failure_modes: "all born together; differs on re-render."
detection: "pulsing; segment seams."
repair: "random phase from the seed; no accumulation."
validation: "rendering t=0.4 then t=2 equals rendering t=2 directly."
fallback: "a few animated cards"
test_result: "passed; picture difference 3.51; same t -> same picture, any order"
```

Code (part of `src/fx/particles.js`):

<!-- file: src/fx/particles.js part 2/15 -->
````js
// #region T69
/** ONE particle system. State is a PURE function of (seed, index, t): no stored state, any frame order. */
export function emitter({ count = 200, life = 1.5, origin = [0, 0, 0], velocity = [0, 1.5, 0], spread = [0.4, 0.3, 0.4], gravity = -1, size = 0.12, color = 0xffc070, additive = true, seed = 1, start = 0, stop = Infinity } = {}) {
  const R = rand(seed), P = [];
  for (let i = 0; i < count; i++) P.push({ phase: R() * life, v: [0, 1, 2].map((k) => velocity[k] + (R() - 0.5) * 2 * spread[k]), s: 0.6 + R() * 0.8 });
  const mat = new THREE.SpriteMaterial({ map: softDot(), color, transparent: true, depthWrite: false, blending: additive ? THREE.AdditiveBlending : THREE.NormalBlending });
  if (!additive) { mat.alphaMap = softDot(); mat.map = null; }
  const group = new THREE.Group(), sprites = P.map(() => { const s = new THREE.Sprite(mat.clone()); group.add(s); return s; });
  const update = (t) => P.forEach((p, i) => {
    const local = t - start - p.phase, born = local - ((local % life) + life) % life; // time of this particle's last birth
    const age = local - born, alive = local >= 0 && born + p.phase < stop - start, s = sprites[i];
    s.visible = alive; if (!alive) return;
    const u = age / life;
    s.position.set(origin[0] + p.v[0] * age, origin[1] + p.v[1] * age + 0.5 * gravity * age * age, origin[2] + p.v[2] * age);
    s.scale.setScalar(size * p.s * (additive ? 1 - u * 0.6 : 0.6 + u * 1.8));
    s.material.opacity = Math.min(1, u * 8) * (1 - u);
  });
  return { group, update };
}
// #endregion
````

### T70 Fluid Simulation

```yaml
meaning: "Velocity and density move each other while staying divergence free."
category: "Particles"
purpose: "curling smoke or ink on a 2D plane"
data_prerequisites: "fixed time step, bake before reading"
math: "semi-Lagrangian backtrace; 30 Jacobi iterations."
algorithm: "1 add source. 2 buoyancy. 3 advect velocity. 4 project. 5 advect density."
apis_shaders: "fluid2D(n).step(); fluidTexture(sim)"
integration: "simulate steps = round(t*fps) once, cache frames."
best_use: "a smoke card, ink transition"
avoid: "3D volume, large n (cost n^2 x iterations)"
performance_cost: "low; demo frame 44 ms off, 38 ms on (540x960, CPU rendering, one sample)"
failure_modes: "blow-up; result depends on frame order."
detection: "NaN; different picture after resume."
repair: "clamp sample coordinates; bake sequentially from 0."
validation: "density finite and rising."
fallback: "particle smoke"
test_result: "passed; picture difference 19.05; smoke risen 188.5"
```

Code (part of `src/fx/particles.js`):

<!-- file: src/fx/particles.js part 14/15 -->
````js
// #region T70
/** 2D fluid on a grid (semi-Lagrangian advection + pressure projection). Simulate once from t=0 in fixed steps. */
export function fluid2D(n = 64) {
  const N = n * n, u = new Float32Array(N), v = new Float32Array(N), d = new Float32Array(N), p = new Float32Array(N), div = new Float32Array(N), tmp = new Float32Array(N);
  const id = (x, y) => Math.max(0, Math.min(n - 1, y)) * n + Math.max(0, Math.min(n - 1, x));
  const sample = (f, x, y) => { x = Math.max(0, Math.min(n - 1.001, x)); y = Math.max(0, Math.min(n - 1.001, y)); const i = x | 0, j = y | 0, a = x - i, b = y - j;
    return (f[id(i, j)] * (1 - a) + f[id(i + 1, j)] * a) * (1 - b) + (f[id(i, j + 1)] * (1 - a) + f[id(i + 1, j + 1)] * a) * b; };
  const advect = (f, dt) => { for (let y = 0; y < n; y++) for (let x = 0; x < n; x++) tmp[id(x, y)] = sample(f, x - u[id(x, y)] * dt, y - v[id(x, y)] * dt); f.set(tmp); };
  const project = () => {
    for (let y = 0; y < n; y++) for (let x = 0; x < n; x++) { div[id(x, y)] = 0.5 * (u[id(x + 1, y)] - u[id(x - 1, y)] + v[id(x, y + 1)] - v[id(x, y - 1)]); p[id(x, y)] = 0; }
    for (let it = 0; it < 30; it++) for (let y = 0; y < n; y++) for (let x = 0; x < n; x++) p[id(x, y)] = (p[id(x - 1, y)] + p[id(x + 1, y)] + p[id(x, y - 1)] + p[id(x, y + 1)] - div[id(x, y)]) / 4;
    for (let y = 1; y < n - 1; y++) for (let x = 1; x < n - 1; x++) { u[id(x, y)] -= 0.5 * (p[id(x + 1, y)] - p[id(x - 1, y)]); v[id(x, y)] -= 0.5 * (p[id(x, y + 1)] - p[id(x, y - 1)]); }
  };
  return {
    density: d, n,
    step(dt = 1) {
      for (let y = 2; y < 7; y++) for (let x = n / 2 - 4; x < n / 2 + 4; x++) { d[id(x, y)] = 1; v[id(x, y)] = 2.2; u[id(x, y)] = Math.sin(x * 1.7) * 0.4; }
      for (let y = 0; y < n; y++) for (let x = 0; x < n; x++) v[id(x, y)] += d[id(x, y)] * 0.04 * dt; // buoyancy
      advect(u, dt); advect(v, dt); project(); advect(d, dt);
      for (let i = 0; i < N; i++) d[i] *= 0.992;
    },
  };
}
export function fluidTexture(sim) {
  const data = new Uint8Array(sim.n * sim.n * 4), tex = new THREE.DataTexture(data, sim.n, sim.n);
  tex.magFilter = THREE.LinearFilter; tex.colorSpace = THREE.SRGBColorSpace;
  const update = () => { for (let i = 0; i < sim.n * sim.n; i++) { const a = Math.min(1, sim.density[i]); data.set([235, 238, 250, a * 255], i * 4); } tex.needsUpdate = true; };
  return { tex, update };
}
// #endregion
````

### T71 Rigid Body Dynamics

```yaml
meaning: "Gravity, velocity and collision impulses."
category: "Physics"
purpose: "believable falling and colliding objects"
data_prerequisites: "initial positions and radii"
math: "semi-implicit Euler, 4 substeps; restitution 0.55."
algorithm: "1 integrate. 2 floor. 3 pair separation and impulse. 4 record."
apis_shaders: "simulateSpheres(bodies,{duration})"
integration: "mesh.position.copy(pose(t)[i])."
best_use: "balls, rubble approximated by spheres"
avoid: "complex shapes or stacks that must be exact (animate by keys)"
performance_cost: "low; demo frame 42 ms off, 32 ms on (540x960, CPU rendering, one sample)"
failure_modes: "tunnelling; jitter; non-determinism."
detection: "overlap; bodies under floor."
repair: "more substeps, smaller speeds; never step inside render."
validation: "overlap below 0.06 m, none under floor."
fallback: "keyframed arcs with bounce ease"
test_result: "passed; picture difference 8.41; worst overlap 0.000 m, none below floor"
```

Code (part of `src/fx/geometry.js`):

<!-- file: src/fx/geometry.js part 14/15 -->
````js
// #region T71
/** Rigid bodies (spheres + floor): simulated ONCE in fixed steps and recorded, then looked up by time. */
export function simulateSpheres(bodies, { duration = 4, fps = 60, sub = 4, gravity = -9.8, bounce = 0.55, friction = 0.985 } = {}) {
  const P = bodies.map((b) => ({ p: new THREE.Vector3(...b.p), v: new THREE.Vector3(...(b.v || [0, 0, 0])), r: b.r }));
  const frames = [], dt = 1 / fps / sub;
  for (let f = 0; f <= duration * fps; f++) {
    frames.push(P.map((b) => b.p.clone()));
    for (let s = 0; s < sub; s++) {
      for (const b of P) {
        b.v.y += gravity * dt; b.p.addScaledVector(b.v, dt);
        if (b.p.y < b.r) { b.p.y = b.r; if (b.v.y < 0) b.v.y *= -bounce; b.v.x *= friction; b.v.z *= friction; }
      }
      for (let i = 0; i < P.length; i++) for (let j = i + 1; j < P.length; j++) {
        const a = P[i], b = P[j], n = b.p.clone().sub(a.p), d = n.length(), overlap = a.r + b.r - d;
        if (overlap <= 0 || d < 1e-9) continue;
        n.divideScalar(d); a.p.addScaledVector(n, -overlap / 2); b.p.addScaledVector(n, overlap / 2);
        const rel = b.v.clone().sub(a.v).dot(n);
        if (rel < 0) { const imp = (-(1 + bounce) * rel) / 2; a.v.addScaledVector(n, -imp); b.v.addScaledVector(n, imp); }
      }
    }
  }
  return (t) => frames[Math.max(0, Math.min(frames.length - 1, Math.round(t * fps)))];
}
// #endregion
````

### T72 Collision Mesh

```yaml
meaning: "Simple invisible shapes stand in for detailed meshes."
category: "Physics"
purpose: "keep things from passing through characters and furniture"
data_prerequisites: "proxy shapes per object"
math: "closest point on segment; move to radius."
algorithm: "1 define proxies. 2 test. 3 push along the normal."
apis_shaders: "pushOutOfCapsule(p,a,b,r); pushOutOfBox(p,box,r)"
integration: "apply to targets before posing."
best_use: "camera, props, particles, hand targets"
avoid: "testing against render triangles"
performance_cost: "low; demo frame 155 ms off, 74 ms on (540x960, CPU rendering, one sample)"
failure_modes: "hand inside torso; jumpy push direction."
detection: "intersection in stills."
repair: "larger radius; choose a consistent side."
validation: "pushed point lies exactly on the surface."
fallback: "increase distance by hand"
test_result: "passed; picture difference 5.69; point pushed to the capsule surface"
```

Code (part of `src/fx/geometry.js`):

<!-- file: src/fx/geometry.js part 12/15 -->
````js
// #region T72
/** Collision meshes: collide against SIMPLE shapes (sphere, capsule, box), never against the render mesh. */
export function pushOutOfCapsule(p, a, b, radius) {
  const ab = b.clone().sub(a), u = Math.max(0, Math.min(1, p.clone().sub(a).dot(ab) / ab.lengthSq()));
  const c = a.clone().addScaledVector(ab, u), d = p.clone().sub(c), len = d.length();
  if (len >= radius) return false;
  p.copy(c).addScaledVector(len > 1e-9 ? d.divideScalar(len) : new THREE.Vector3(0, 1, 0), radius);
  return true;
}
export function pushOutOfBox(p, box, r = 0) {
  const b = box.clone().expandByScalar(r);
  if (!b.containsPoint(p)) return false;
  const opts = [['x', b.min.x], ['x', b.max.x], ['y', b.min.y], ['y', b.max.y], ['z', b.min.z], ['z', b.max.z]];
  const [k, v] = opts.sort((i, j) => Math.abs(p[i[0]] - i[1]) - Math.abs(p[j[0]] - j[1]))[0];
  p[k] = v; return true;
}
// #endregion
````

# Chapter 18 - Reusable Asset and Component Architecture

**Chapter card**

```yaml
CONCEPT: "an asset is a named builder with parameters"
PURPOSE: "build once, reuse everywhere"
INPUTS: "parameters and the env object"
DECISION: "add a parameter before copying a builder"
ALGORITHM: "validate -> build -> register name -> reuse"
ARCHITECTURE: "registries PRESETS, FACES, POSES, SETS, LIGHTS"
IMPLEMENTATION: "src/body.js, src/library.js, src/sets.js, src/look.js"
INTEGRATION: "film.js refers to assets by name only"
DO: "seed every variation"
DON'T: "paste geometry code into film.js"
DIAGNOSTICS: "a catalog still of the asset"
ACCEPTANCE: "a new film needs no edit of an existing builder"
```

```yaml
MODULE_10:
  what_you_learn: build once, place many times, change in one place
  why: reuse is the largest saving of tokens, time and errors
  problem: every film rebuilding characters and sets from scratch
  decision: every asset is a named builder with parameters; films refer to names only
  procedure: [define id, parameters, dependencies, bounds, tests, version, cache, disposal]
  code: PRESETS, POSES, FACES, SETS, LIGHTS, materialFactory, segment cache
  correct_result: a new film needs only film.js, script and voice
  incorrect_result: copied and edited geometry code per film
  detection: diff of src/ between films
  repair: move the change into a parameter of the shared builder
  completion: [no film-specific code outside film.js]
```

## 18.1 Asset contract

| field | rule | example |
|---|---|---|
| stable ID | lower-case name used in film.js | `rooftop`, `leo`, `shrug` |
| type | character, set, prop, pose, face, light, effect | set |
| parameters | plain data, with defaults | `{name:'room', night:true}` |
| dependencies | only env (THREE, materials, mode) and core | - |
| construction | pure and seeded | `rng(seed)` |
| materials | from the factory `env.mat(color)` | cached |
| bounds | metres, origin at base centre | character 1.75 tall |
| transform | y up, faces +Z, left +X | - |
| tests | validator + catalog still | - |
| version | bump a comment when look changes | invalidates segments via source hash |
| cache key | settings JSON (sets), sha1 of source+shot (video segments) | capture.mjs |
| disposal | page closes per run; long-lived effects dispose targets | `renderTarget.dispose()` |

## 18.2 Instancing, merging, caching, invalidation, variation

```yaml
instancing: "same geometry and material -> InstancedMesh (T16)"
merging:    "static, same material -> one BufferGeometry; do not merge things that must be culled separately"
caching:    "materials by colour+options; sets by JSON spec; video by shot"
invalidation: "any change in src/ (except film*.js) or vendor/ re-renders all; a change in one shot re-renders that shot; a change in words re-renders all"
variation:  "seeded colour, scale and rotation from one asset; never Math.random"
```

# Chapter 19 - Software Engineering and Code Quality

**Chapter card**

```yaml
INPUTS: "a change request"
DECISION: "data change first, code change only if data cannot express it"
ARCHITECTURE: "19.1"
IMPLEMENTATION: "the files listed in 19.1"
INTEGRATION: "19.4"
DIAGNOSTICS: "the error message, then check, then a still"
```

```yaml
CONCEPT:        code that a weaker agent cannot easily break
PURPOSE:        fewer errors is the biggest cost saving
ALGORITHM:      data -> validated -> pure evaluation -> draw
DO:             edit data; keep modules as delivered; run check after every change
DON'T:          rewrite a working module because of one failing shot
ACCEPTANCE:     tsc passes (if present), check passes, gallery passes after library edits
```

## 19.1 Project structure and ownership

```text
project/
  script.txt            narration text (input)
  data/                 generated timing and audio          (tools/align.py owns it)
  src/film.js           THE ONLY FILE YOU NORMALLY EDIT
  src/core.js           pure maths, easing, seeded random, time anchors
  src/geo.js            mesh builders and geometry validation
  src/face.js body.js   character construction
  src/library.js        poses and faces
  src/perform.js        rig and time evaluation
  src/camera.js         camera solver
  src/look.js sets.js   light, lens, captions, environments
  src/stage.js main.js  assembly, validation, page API
  src/fx/               72 technique implementations + test bench
  tools/                audit, align, vendor, capture, verify, gallery
  vendor/               three.js (never edit)
  review/  renders/     outputs (safe to delete)
```

## 19.2 The eighteen principles

1. strict typing where useful (types.d.ts) 2. one source of truth (film.js) 3. deterministic 4. seeded randomness 5. validated schemas (unknown fields throw) 6. no unverified APIs 7. pure functions of time 8. build once, draw many 9. small modules with one job 10. no hidden global state 11. errors name the valid options 12. constants in one place 13. real units (metres, seconds, degrees) 14. explicit coordinate system (06.4) 15. regression checks (check + gallery) 16. resumable work 17. log what was done 18. never edit vendor code.

## 19.3 Anti-patterns

| anti-pattern | why it fails | correct form |
|---|---|---|
| `requestAnimationFrame` drives the film | frames depend on speed | `render(t)` |
| `x += speed` | order dependent | `x = x0 + v*t` |
| typed seconds `at: 7.3` | breaks with new audio | `at: {word:'saw'}` |
| `try {} catch {}` around drawing | silent black frames | let it throw |
| new material per frame | memory growth | factory cache |
| Euler lerp | flips | slerp (T12) |

## 19.4 Using a technique in a film

The demos in `src/fx/*` show each call. To use one inside the kit:
1. Import the exported function into `sets.js` (geometry, particles, materials, lights) or `look.js` (post effects).
2. Create objects once in the set builder; call its `update(t)` from the set's `update(t)`.
3. Never copy the demo wrapper; copy the call.
4. Run `node tools/capture.mjs check` and look at shots.
Integration of a specific technique into a specific film was NOT tested; only the technique itself was.

### Adding a technique's colour transform into a post chain
Custom post shaders here end with `toSRGB(aces(...))`. Do not also enable renderer tone mapping output on top of them.

# Chapter 20 - Performance, Cost, Production Optimization

**Chapter card**

```yaml
INPUTS: "audit timing and shot list"
ALGORITHM: "20.1"
ARCHITECTURE: "per-shot cache keyed by source and shot"
IMPLEMENTATION: "tools/capture.mjs"
INTEGRATION: "the estimate is told to the user before the render"
DO: "preview before final"
DON'T: "lower face quality silently"
DIAGNOSTICS: "time per frame printed during the render"
```

```yaml
CONCEPT:        cost = reasoning tokens + render time + rework + quality lost to errors
PURPOSE:        spend once, on the right things
DECISION:       cheapest fix first: plan > check > stills > draft > final
ACCEPTANCE:     no full render before a clean check and a looked-at shot sheet
```

## 20.1 The order that saves the most

| step | typical time here | catches |
|---|---|---|
| plan on paper | - | wrong story |
| `check` | 2-10 s | crashes, sliding, framing, occlusion |
| `shots` sheet | 30-60 s | wrong look |
| `stills` of risky times | seconds each | details |
| `video --draft` | ~0.36 s/frame | timing and motion |
| `video` final | 0.6-0.8 s/frame, 1.6 with dof | - |

A 60 s film is 1800 frames: about 11 minutes as draft, 20-30 minutes at full size on a 2-core machine without GPU. Say this to the user before starting. These are estimates scaled from per-frame measurements.

## 20.2 Long renders and time limits

Rendering is resumable by shot. If your command time limit is shorter than the render, run it in the background (`nohup node tools/capture.mjs video renders/film.mp4 > renders/log.txt 2>&1 &`) and read the log, or simply run the same command again: finished shots are reused. Keep shots under about 6 s so one shot always fits.

## 20.3 Levers, in order

1. Fix only the failing shot (others are reused).  2. Draft for review.  3. Fewer `dof` shots.  4. Instancing and LOD (T16, T49).  5. Smaller shadow box, not bigger map.  6. 24 fps.  7. 720x1280 (tell the user).  Never reduce anti-aliasing or geometry on faces to save time without saying so.

Measured on the test machine: turning anti-aliasing off roughly halves frame time but leaves jagged edges; the kit keeps it on.

## 20.4 Token discipline

Extract code, do not retype it. Read a module only when you must change it. Look at one contact sheet instead of many single frames. Write the plan once and edit it.

# Chapter 21 - Rendering, Encoding, Validation, Recovery

**Chapter card**

```yaml
CONCEPT: "a video is delivered only after the file itself is checked"
PURPOSE: "no silent, short or black files"
INPUTS: "finished mp4, film.js, review images"
DECISION: "critical and major faults block delivery"
ALGORITHM: "preflight -> render -> verify -> look -> report"
ARCHITECTURE: "capture.mjs renders, verify.mjs judges the file"
IMPLEMENTATION: "tools/capture.mjs, tools/verify.mjs"
INTEGRATION: "verify reads what capture wrote"
DO: "rank faults by severity"
DON'T: "trust an exit code alone"
DIAGNOSTICS: "21.4 and 21.5"
ACCEPTANCE: "VERIFY OK and an honest report"
```

```yaml
MODULE_11:
  what_you_learn: to inspect, diagnose and repair
  why: first renders always have faults
  problem: several faults seen at once invite random edits
  decision: rank by severity, fix one cause, re-run the same check
  procedure: [check, sheet, list faults, classify, repair worst, repeat]
  code: stage.validate, capture.mjs
  correct_result: fault count only goes down
  incorrect_result: a fix creates two new faults
  detection: compare review/validate.json and sheets before and after
  repair: undo, find the real cause
  completion: [no critical or major fault]
MODULE_12:
  what_you_learn: to deliver a file that provably works
  why: a rendered file can still be silent, short or black
  problem: assuming success from exit code 0 of the renderer
  decision: verify.mjs is the gate
  procedure: [render, verify, look at contact sheet, listen check by numbers, report]
  code: tools/verify.mjs
  correct_result: VERIFY OK and an honest report
  incorrect_result: delivery without verification
  detection: no verify output in the report
  repair: run it
  completion: [VERIFY OK, contact sheet looked at, limits stated]
```

## 21.1 Preflight

- [ ] audit OK  - [ ] real voiceover aligned (not `--estimate`)  - [ ] check 0 FAIL on the final film  - [ ] shots sheet looked at  - [ ] disk space free  - [ ] old renders/ not needed

## 21.2 Commands

```bash
python3 tools/align.py script.txt voice.wav
node tools/capture.mjs check
node tools/capture.mjs shots review/shots.jpg
node tools/capture.mjs stills review "1.2,4.0"
node tools/capture.mjs video renders/draft.mp4 --draft
node tools/capture.mjs video renders/film.mp4
node tools/verify.mjs renders/film.mp4                  # draft: add --width=540 --height=960
```

**File `tools/capture.mjs`**

<!-- file: tools/capture.mjs part 1/1 -->
````js
// Run from the project folder.
//   node tools/capture.mjs check                       load + automatic QA; exit code 1 on any FAIL
//   node tools/capture.mjs shots review/shots.jpg      start / middle / end of every shot on one sheet
//   node tools/capture.mjs sheet review/all.jpg 0.5    a frame every 0.5 s
//   node tools/capture.mjs stills review "1.2,4.0"     full-size frames
//   node tools/capture.mjs catalog faces|poses out.jpg [name,name]
//   node tools/capture.mjs video renders/film.mp4 [--draft]   resumable: unchanged shots are not re-rendered
import { spawn, spawnSync } from 'node:child_process';
import { createHash } from 'node:crypto';
import fs from 'node:fs';
import path from 'node:path';
import { ROOT, openPage, dataUrl, save } from './browser.mjs';

const args = process.argv.slice(2), flags = new Set(args.filter((a) => a.startsWith('--')));
const [mode, ...rest] = args.filter((a) => !a.startsWith('--'));
const draft = flags.has('--draft');
const filmArg = args.find((a) => a.startsWith('--film='))?.slice(7);
const query = (draft ? '&draft=1' : '') + (filmArg ? `&film=${filmArg}` : '');

const sheetScript = (times, cols, label) => `(() => { const times = ${JSON.stringify(times)}, tw = 270, th = 480, cols = ${cols};
  const s = document.createElement('canvas'); s.width = cols * tw; s.height = Math.ceil(times.length / cols) * th; const c = s.getContext('2d');
  c.fillStyle = '#000'; c.fillRect(0, 0, s.width, s.height);
  const cv = document.getElementById('cv');
  times.forEach((q, i) => { KIT.draw(q[0]); const x = (i % cols) * tw, y = Math.floor(i / cols) * th; c.drawImage(cv, x, y, tw, th);
    c.fillStyle = 'rgba(0,0,0,.72)'; c.fillRect(x, y, tw, 26); c.fillStyle = '#fff'; c.font = '700 17px sans-serif'; c.textBaseline = 'middle'; c.fillText(q[1] + '  ' + q[0].toFixed(2) + 's', x + 8, y + 14); });
  return s.toDataURL('image/jpeg', 0.88); })()`;

function sourceHash() {
  const h = createHash('sha1');
  const walk = (d) => fs.readdirSync(d, { withFileTypes: true }).sort((a, b) => a.name.localeCompare(b.name)).forEach((e) => {
    const f = path.join(d, e.name);
    if (e.isDirectory()) walk(f); else if (!/film[^/]*\.js$/.test(e.name)) h.update(e.name).update(fs.readFileSync(f));
  });
  walk(path.join(ROOT, 'src')); walk(path.join(ROOT, 'vendor'));
  return h.digest('hex');
}

async function video(out) {
  const page = await openPage(query);
  const info = JSON.parse(await page.ev('JSON.stringify({d: KIT.duration, fps: KIT.fps, shots: KIT.shots})'));
  const film = await page.ev(`import('./src/${filmArg || 'film'}.js').then((m) => JSON.stringify(m.FILM))`);
  const words = fs.readFileSync(path.join(ROOT, 'data/words.json'), 'utf8');
  const F = JSON.parse(film), base = sourceHash() + JSON.stringify([F.mode, F.fps, F.cast, draft, info.d]) + words;
  const segDir = path.join(ROOT, 'renders/segments'); fs.mkdirSync(segDir, { recursive: true });
  const list = [], t0 = Date.now(); let rendered = 0, reused = 0;
  for (let i = 0; i < info.shots.length; i++) {
    const s = info.shots[i], a = Math.round(s.start * info.fps), b = Math.round(s.end * info.fps);
    const key = createHash('sha1').update(base + JSON.stringify([F.shots[i], a, b])).digest('hex').slice(0, 16);
    const seg = path.join(segDir, `${key}.mp4`);
    list.push(seg);
    if (fs.existsSync(seg)) { reused++; console.log(`${s.id}: unchanged, reused`); continue; }
    const tmp = seg + '.part.mp4';
    const ff = spawn('ffmpeg', ['-y', '-loglevel', 'error', '-f', 'image2pipe', '-framerate', String(info.fps), '-i', '-',
      '-c:v', 'libx264', '-preset', draft ? 'ultrafast' : 'medium', '-crf', draft ? '28' : '18', '-pix_fmt', 'yuv420p', '-r', String(info.fps), tmp], { stdio: ['pipe', 'inherit', 'inherit'] });
    const done = new Promise((res) => ff.on('close', res));
    const t1 = Date.now();
    for (let f = a; f < b; f++) {
      const jpg = dataUrl(await page.ev(`KIT.frame(${f / info.fps}, 0.93)`));
      if (!ff.stdin.write(jpg)) await new Promise((r) => ff.stdin.once('drain', r));
    }
    ff.stdin.end();
    if ((await done) !== 0) throw new Error(`ffmpeg failed on ${s.id}`);
    fs.renameSync(tmp, seg); rendered++; // only a complete segment gets the final name, so a crash resumes cleanly
    console.log(`${s.id}: ${b - a} frames, ${((Date.now() - t1) / (b - a)).toFixed(0)} ms/frame`);
  }
  const errors = page.logs.filter((l) => /^(EXCEPTION|ERROR)/.test(l));
  page.close();
  if (errors.length) throw new Error('Errors during rendering:\n' + errors.slice(0, 10).join('\n'));
  const txt = path.join(segDir, 'list.txt'); fs.writeFileSync(txt, list.map((f) => `file '${f}'`).join('\n'));
  fs.mkdirSync(path.dirname(path.resolve(out)), { recursive: true });
  const audio = ['data/mix.wav', 'data/narration.wav'].map((f) => path.join(ROOT, f)).find((f) => fs.existsSync(f));
  const cmd = ['-y', '-loglevel', 'error', '-f', 'concat', '-safe', '0', '-i', txt];
  if (audio) cmd.push('-i', audio, '-map', '0:v', '-map', '1:a', '-af', 'loudnorm=I=-14:TP=-1.5:LRA=11,apad', '-ar', '48000', '-c:a', 'aac', '-b:a', '192k', '-t', String(info.d));
  cmd.push('-c:v', 'copy', '-movflags', '+faststart', path.resolve(out));
  if (spawnSync('ffmpeg', cmd, { stdio: 'inherit' }).status !== 0) throw new Error('ffmpeg mux failed');
  console.log(`wrote ${out}: ${rendered} shot(s) rendered, ${reused} reused, ${((Date.now() - t0) / 1000).toFixed(0)} s, audio: ${audio ? path.basename(audio) : 'none'}`);
}

async function main() {
  if (mode === 'video') return video(rest[0] || 'renders/film.mp4');
  if (!['check', 'shots', 'sheet', 'stills', 'catalog'].includes(mode)) { console.log(fs.readFileSync(new URL(import.meta.url), 'utf8').split('\nimport')[0]); process.exit(2); }
  const page = await openPage(query);
  let failed = false;
  try {
    const shots = JSON.parse(await page.ev('JSON.stringify(KIT.shots)'));
    if (mode === 'check') {
      for (const s of shots) console.log(`${s.id}  ${s.start.toFixed(2)}-${s.end.toFixed(2)}  ${s.note}`);
      const t0 = Date.now(), issues = JSON.parse(await page.ev('JSON.stringify(KIT.validate(1/15))'));
      await page.ev('KIT.draw(0.5)');
      console.log('stats', await page.ev('JSON.stringify(KIT.stats())'));
      for (const i of issues) console.log(`${i.level}  ${i.shot}  t=${i.t}  ${i.msg}  (x${i.count})`);
      for (const l of page.logs) console.log('page: ' + l.slice(0, 300));
      const fails = issues.filter((i) => i.level === 'FAIL').length + page.logs.filter((l) => /^(EXCEPTION|ERROR)/.test(l)).length;
      fs.mkdirSync(path.join(ROOT, 'review'), { recursive: true }); fs.writeFileSync(path.join(ROOT, 'review/validate.json'), JSON.stringify(issues, null, 1));
      console.log(`${fails ? 'CHECK FAILED' : 'CHECK OK'}: ${fails} fail, ${issues.filter((i) => i.level === 'WARN').length} warn, ${((Date.now() - t0) / 1000).toFixed(1)} s`);
      failed = fails > 0;
    }
    if (mode === 'shots') {
      const times = shots.flatMap((s) => [[s.start + 0.02, s.id + ' start'], [(s.start + s.end) / 2, s.id + ' mid'], [s.end - 0.05, s.id + ' end']]);
      save(rest[0] || 'review/shots.jpg', await page.ev(sheetScript(times, 6, true)));
    }
    if (mode === 'sheet') {
      const d = await page.ev('KIT.duration'), step = +(rest[1] || 0.5), times = [];
      for (let t = 0; t < d; t += step) times.push([+t.toFixed(3), shots.filter((s) => s.start <= t).pop().id]);
      save(rest[0] || 'review/all.jpg', await page.ev(sheetScript(times, 8, true)));
    }
    if (mode === 'stills') for (const t of String(rest[1]).split(',')) save(path.join(rest[0], `t${(+t).toFixed(2)}.jpg`), await page.ev(`KIT.frame(${+t}, 0.92)`));
    if (mode === 'catalog') save(rest[1], await page.ev(`KIT.catalog(${JSON.stringify(rest[0])}, ${rest[2] ? JSON.stringify(rest[2].split(',')) : 'null'}, ${rest[0] === 'faces' ? 8 : 7})`));
    if (mode !== 'check') { for (const l of page.logs) console.log('page: ' + l.slice(0, 300)); console.log('done'); }
  } finally { page.close(); }
  if (failed) process.exitCode = 1;
}
main().catch((e) => { console.error(e.message || e); process.exit(1); });
````

**File `tools/verify.mjs`**

<!-- file: tools/verify.mjs part 1/1 -->
````js
// node tools/verify.mjs renders/film.mp4 [--width=1080 --height=1920]  -> checks the FINISHED file. Exit 1 = do not deliver.
import { spawnSync } from 'node:child_process';
import fs from 'node:fs';
import path from 'node:path';
import { ROOT } from './browser.mjs';

const file = process.argv[2], opt = (k, d) => +(process.argv.find((a) => a.startsWith(`--${k}=`))?.split('=')[1] ?? d);
if (!file) { console.log('usage: node tools/verify.mjs <file.mp4> [--width=1080 --height=1920 --fps=30]'); process.exit(2); }
const W = opt('width', 1080), H = opt('height', 1920), FPS = opt('fps', 30);
const results = [], add = (name, ok, detail) => results.push({ name, ok, detail });
const run = (cmd, args) => spawnSync(cmd, args, { encoding: 'utf8', maxBuffer: 64 * 1024 * 1024 });

add('file exists and is not empty', fs.existsSync(file) && fs.statSync(file).size > 10000, fs.existsSync(file) ? `${(fs.statSync(file).size / 1e6).toFixed(2)} MB` : 'missing');
if (results[0].ok) {
  const probe = JSON.parse(run('ffprobe', ['-v', 'error', '-count_frames', '-show_streams', '-show_format', '-of', 'json', file]).stdout || '{}');
  const v = probe.streams?.find((s) => s.codec_type === 'video'), a = probe.streams?.find((s) => s.codec_type === 'audio');
  const words = path.join(ROOT, 'data/lines.json'), want = fs.existsSync(words) ? JSON.parse(fs.readFileSync(words, 'utf8')).duration : null;
  const dur = +(probe.format?.duration ?? 0);
  add('video codec h264 / yuv420p', v?.codec_name === 'h264' && v?.pix_fmt === 'yuv420p', `${v?.codec_name} ${v?.pix_fmt}`);
  add('resolution', v?.width === W && v?.height === H, `${v?.width}x${v?.height}, want ${W}x${H}`);
  add('frame rate', v?.r_frame_rate === `${FPS}/1`, v?.r_frame_rate);
  add('duration matches the narration', want === null || Math.abs(dur - want) < 0.15, `${dur.toFixed(2)}s, narration ${want?.toFixed(2)}s`);
  const frames = +(v?.nb_read_frames ?? 0);
  add('frame count', Math.abs(frames - dur * FPS) <= 2, `${frames} frames`);
  add('audio stream aac', a?.codec_name === 'aac', a?.codec_name ?? 'none');
  add('audio and video end together', !!a && Math.abs(+a.duration - +v.duration) < 0.15, a ? `audio ${(+a.duration).toFixed(2)}s video ${(+v.duration).toFixed(2)}s` : 'no audio');
  const dec = run('ffmpeg', ['-v', 'error', '-i', file, '-f', 'null', '-']);
  add('decodes without errors', dec.status === 0 && !dec.stderr.trim(), dec.stderr.trim().slice(0, 200) || 'clean');
  const black = [...run('ffmpeg', ['-i', file, '-vf', 'blackdetect=d=0.25:pix_th=0.05', '-an', '-f', 'null', '-']).stderr.matchAll(/black_start:([\d.]+) black_end:([\d.]+)/g)].map((m) => [+m[1], +m[2]]);
  const bad = black.filter(([s, e]) => !(s < 0.05 && e < 0.6) && !(e > dur - 0.05 && e - s < 0.8)); // fades at the very start/end are fine
  add('no unexpected black stretches', bad.length === 0, bad.length ? JSON.stringify(bad) : 'none');
  const vol = run('ffmpeg', ['-i', file, '-af', 'volumedetect', '-vn', '-f', 'null', '-']).stderr.match(/mean_volume: (-?[\d.]+) dB/);
  add('audio is not silent', !!vol && +vol[1] > -45, vol ? `mean ${vol[1]} dB` : 'no audio measured');
  const dir = path.join(ROOT, 'review/final'); fs.mkdirSync(dir, { recursive: true });
  run('ffmpeg', ['-y', '-v', 'error', '-i', file, '-vf', `fps=12/${Math.max(1, dur)},scale=270:-1,tile=6x2`, '-frames:v', '1', path.join(dir, 'contact.jpg')]);
  add('contact sheet written (LOOK at it before delivering)', fs.existsSync(path.join(dir, 'contact.jpg')), path.join('review/final', 'contact.jpg'));
}
for (const r of results) console.log(`${r.ok ? 'PASS' : 'FAIL'}  ${r.name.padEnd(48)} ${r.detail}`);
const fails = results.filter((r) => !r.ok).length;
console.log(fails ? `VERIFY FAILED: ${fails}` : 'VERIFY OK');
process.exit(fails ? 1 : 0);
````

## 21.3 Severity

| level | examples | rule |
|---|---|---|
| critical | crash, no audio, black stretch, missing character | never deliver |
| major | broken limb, sliding feet, face hidden or cut, captions over eyes, wrong emotion | never deliver |
| minor | slight clipping in the background, one fast-limb warning judged acceptable | may deliver, list it |

## 21.4 Failure table (validator and renderer messages)

| message | cause | repair |
|---|---|---|
| unknown field / pose / face | typo | use a listed name |
| planted foot is sliding | stance changed while planted | longer dur, or separate walk and pose keys |
| turns N degrees per frame | dur too short | raise `dur` to 0.6+ |
| floor is out of reach | hips too high for the legs | lower hipsY change or stance width |
| face is out of frame | framing | change `on`, size, sx, sy |
| face sits behind the captions | subject too low | raise sy |
| face is hidden behind scenery / character | camera or placement | change az by 15-30 or sx |
| camera is below the floor | el too negative | raise el |
| shot shorter than 0.8 s | anchors too close | merge shots |
| page failed to load | syntax error in film.js | read the printed line |
| ffmpeg failed | disk full or bad frame size | free space; even width and height |

## 21.5 Visual diagnosis (what the validator cannot see)

| you see | cause | repair |
|---|---|---|
| hand inside torso or face | angle pose too closed | use an IK target or increase Out |
| hands in front of mouth in a close-up | pose too high | other pose or wider size |
| identical consecutive shots | planning | change size two steps or az 30+ |
| stiff acting | one key only | add eyes-then-body keys (14.2) |
| dull face at night | low fill | golden/indoor, or raise hemisphere |
| empty background | azimuth looks away from set | change az or add set detail |

## 21.6 Test categories

1 schema (load), 2 geometry, 3 rig and contact, 4 motion pops, 5 framing and occlusion, 6 captions, 7 determinism (render a frame twice), 8 resume (run video twice: all reused), 9 final file (verify), 10 eyes (contact sheet).

## 21.7 Recovery

Interrupted render: run again. Corrupt segment: delete renders/segments and re-render. Audio changed: re-run align, check, video. Looks changed but segments reused: you edited only film values outside shots and cast; delete renders/segments.

## 21.8 Final report to the user (template)

```text
File: renders/film.mp4  (WxH, fps, seconds, MB)
Checks: check 0 fail / N warn; verify OK (12/12)
Looked at: shot sheet, final contact sheet
Not checked: <for example: listening to the audio, lip sync precision>
Known minor issues: <list or none>
```

# Chapter 22 - Operating Contract, Checklists, References

**Chapter card**

```yaml
CONCEPT: "the rules that hold for every job"
PURPOSE: "one place to check before acting and before delivering"
INPUTS: "the current job state"
DECISION: "if a rule and a shortcut conflict, the rule wins"
ALGORITHM: "read 22.1 at the start, 22.2 at the end"
ARCHITECTURE: "contract -> checklists -> limits -> references"
IMPLEMENTATION: "copy 22.1 into your system prompt"
INTEGRATION: "each chapter's ACCEPTANCE line feeds 22.2"
DO: "report limits"
DON'T: "tick a box you did not check"
DIAGNOSTICS: "an unticked box names the chapter to reopen"
ACCEPTANCE: "all boxes ticked with evidence"
```

## 22.1 Permanent Operating Contract (copy into your system prompt)

```yaml
before_production:
  - run audit; read the script; align the supplied audio
  - write beat sheet, visual bible, shot list, continuity map
  - choose ONE mode (2.5d or 3d)
during_production:
  - edit film.js only unless a new asset is required
  - anchor time to lines and words
  - run check after every edit; look at sheets after every visual change
  - fix one cause at a time
before_final_render:
  - check has 0 FAIL; every WARN examined
  - shots sheet and a draft inspected
  - estimate render time and tell the user
final_delivery:
  - verify.mjs prints VERIFY OK; contact sheet inspected
  - report file path, checks, what was not checked
forbidden:
  - claiming a test or render that did not run
  - inventing APIs, plugins, numbers or files
  - replacing or generating the narration
  - requiring Blender or a game engine
  - primitive stand-ins presented as finished models
  - disconnected limbs, floating face parts, sliding feet, unexplained pose jumps
  - random camera motion; noise or particles used to hide weak geometry
  - delivering with a critical or major fault
```

## 22.2 Final acceptance checklist

- [ ] every narration line has a shot and a change inside it
- [ ] characters keep identity across shots
- [ ] no critical or major fault (21.3)
- [ ] camera moves each have a reason
- [ ] captions readable and not over eyes
- [ ] resolution, fps, codec, duration, audio verified by verify.mjs
- [ ] honest report written

### Module completion and self-assessment

Answer each with evidence (a file, a command output or a still). "No" means reopen that chapter.

| module | chapter | question |
|---|---|---|
| 01 | 01 | Can you name the ten stages and the output of the current one? |
| 02 | 04 | Is every line timed from the supplied audio? |
| 03 | 05 | Does every beat have a planned picture? |
| 04 | 08 | Did geometry validation pass? |
| 05 | 09 | Are characters connected and consistent in catalog stills? |
| 06 | 13 | Are planted feet still and reactions led by eyes and head? |
| 07 | 15 | Does every camera move have a reason and keep the subject? |
| 08 | 16 | Is the face readable in the darkest shot? |
| 09 | 03 | Is the whole film a function of time, with one mode? |
| 10 | 18 | Did the new film reuse builders instead of copying them? |
| 11 | 21 | Were faults ranked and fixed one cause at a time? |
| 12 | 21 | Did verify print VERIFY OK and is the report honest? |

### The twelve connected implementation examples

| example | file | run it with |
|---|---|---|
| environment capability audit | tools/audit.mjs | `node tools/audit.mjs` |
| typed scene and shot config | types.d.ts, src/film.js | `tsc -p jsconfig.json` |
| deterministic frame controller | src/main.js, src/stage.js | `node tools/capture.mjs check` |
| procedural human | src/body.js | catalog stills (09) |
| custom BufferGeometry | src/geo.js | `check` (geometry validation) |
| articulated rig and normalised skin weights | src/body.js, src/geo.js | `check` |
| IK foot and hand contact | src/perform.js | `check` (sliding test) |
| facial emotion transitions | src/face.js, src/perform.js | face catalog stills |
| procedural camera path | src/camera.js | `shots` sheet |
| PBR material and lighting | src/look.js | 3D example stills |
| reusable environment builder | src/sets.js | `shots` sheet |
| diagnostic render and final validation | tools/capture.mjs, tools/verify.mjs | `video --draft`, then verify |

The examples share one data flow: film.js -> stage.js -> perform, camera and look -> main.js -> capture.mjs -> verify.mjs. Errors are thrown with the valid options named; nothing is silently skipped.

## 22.3 What was and was not tested for this document

```yaml
tested_on_the_machine_in_02.2:
  - both example films load and pass `check` with 0 FAIL (3D example keeps a few fast-limb warnings)
  - 72 of 72 technique demos pass the gallery test (render off and on, difference or numeric check)
  - draft export of the 3D example (540x960) and verify.mjs 12/12; second run reused all shots
  - extraction of the code from this document into an empty folder (36 files, byte-identical), then vendor, align --estimate, audit, both checks, gallery 72/72 and tsc
not_tested:
  - getting three.js through npm (the test copied a copy already on the machine; this document does NOT contain three.js)
  - a full-size 1080x1920 export of a whole film
  - a real human voiceover with align.py's pause matching on this kit (only estimated timing)
  - any three.js revision other than r170
  - integration of each technique into a finished film
  - whether a weaker agent can follow this document end to end
```

## 22.4 Research bibliography

| topic | reference | used for |
|---|---|---|
| Chrome WebGL fallback | https://chromium.googlesource.com/chromium/src/+/main/docs/gpu/swiftshader.md | flags in 03.4 |
| SwiftShader removal intent | https://groups.google.com/a/chromium.org/g/blink-dev/c/yhFguWS_3pM | 03.6 |
| Remotion 3D | https://remotion.dev/docs/three | 03.2 |
| Remotion licence | https://www.remotion.dev/docs/license/faq | 03.2 |
| three.js colour management | https://threejs.org/manual/en/color-management.html | 16.3 |
| three.js OutputPass | https://threejs.org/docs/pages/OutputPass.html | T30 |
| three.js release notes summary | https://www.utsubo.com/blog/threejs-2026-what-changed | 03.6 |
| atmospheric scattering | https://developer.nvidia.com/gpugems/GPUGems2/gpugems2_chapter16.html | T04, T64 |
| geometry clipmaps | https://developer.nvidia.com/gpugems/GPUGems2/gpugems2_chapter02.html | T02 |
| erosion | https://cs418.cs.illinois.edu/website/text/erosion.html | T01, T65 |
| wave function collapse | https://github.com/mxgmn/WaveFunctionCollapse | T10 |
| interior mapping | https://joostdevblog.blogspot.com/2018/09/interior-mapping-real-rooms-without.html | T11 |
| blackbody fit | https://tannerhelland.com/2012/09/18/convert-temperature-rgb-algorithm-code.html | T17 |
| two-bone IK | https://theorangeduck.com/page/simple-two-joint | T35 |
| FFmpeg loudnorm | https://ffmpeg.org/doxygen/7.0/af__loudnorm_8c_source.html | 21 |

The ACES curve used is Krzysztof Narkowicz's widely published fit. Formulas in entries without a listed reference come from standard graphics practice and were checked only by running the code.

# Appendix A - Remaining technique-library files

These parts complete the files whose other parts appear inside chapter 17. The extractor joins them automatically. `node tools/gallery.mjs` then renders all 72 demos (off | on) and writes review/fx.jpg and review/fx-results.json; exit code 1 means a technique failed.

**File `gallery.html`**

<!-- file: gallery.html part 1/1 -->
````html
<!doctype html><meta charset="utf-8"><title>technique gallery</title>
<canvas id="cv" width="1080" height="1920" style="width:270px;height:480px"></canvas>
<script type="importmap">{"imports":{"three":"./vendor/three.module.js","three/addons/":"./vendor/addons/"}}</script>
<script type="module" src="src/fx/_gallery.js"></script>
````

**File `tools/gallery.mjs`**

<!-- file: tools/gallery.mjs part 1/1 -->
````js
// node tools/gallery.mjs [--only=terrain,post] [--sheet=review/fx.jpg]
import { writeFileSync, mkdirSync } from 'node:fs';
import path from 'node:path';
import { ROOT, openPage, save } from './browser.mjs';

const arg = (k, d) => (process.argv.find((a) => a.startsWith(`--${k}=`))?.split('=')[1] ?? d);
const only = arg('only', ''), sheet = arg('sheet', 'review/fx.jpg');
const page = await openPage(only ? `&only=${only}` : '', { file: 'gallery.html', global: 'GALLERY' });
const rows = [], tiles = [];
for (const id of await page.ev('GALLERY.names()')) {
  const r = await page.ev(`GALLERY.run(${JSON.stringify(id)})`);
  if (r.tile) tiles.push(r.tile);
  delete r.tile; rows.push(r);
  console.log(`${r.ok ? 'PASS' : 'FAIL'} ${r.id} ${r.name.padEnd(30)} diff=${r.diff} ms ${r.msOff}->${r.msOn} ${r.check ?? ''} ${r.errors?.join(' | ') ?? ''}`);
}
mkdirSync(path.join(ROOT, 'review'), { recursive: true });
if (tiles.length) await save(path.join(ROOT, sheet), await page.ev(`GALLERY.sheet(${JSON.stringify(tiles)})`));
if (!only) writeFileSync(path.join(ROOT, 'review/fx-results.json'), JSON.stringify(rows, null, 1));
const bad = rows.filter((r) => !r.ok).length;
console.log(`${rows.length - bad}/${rows.length} passed`);
await page.close();
process.exit(bad ? 1 : 0);
````


**File `src/fx/_lab.js`, part 1 of 1**

<!-- file: src/fx/_lab.js part 1/1 -->
````js
// @ts-check
/** Tiny test bench shared by every technique demo. Not needed by a film; needed to PROVE a technique works. */
import * as THREE from 'three';

export { THREE };

export function camera(pos = [0, 2.2, 6], look = [0, 0.8, 0], fov = 40, aspect = 9 / 16) {
  const c = new THREE.PerspectiveCamera(fov, aspect, 0.1, 200);
  c.position.set(pos[0], pos[1], pos[2]); c.lookAt(look[0], look[1], look[2]); c.updateMatrixWorld();
  return c;
}

/** A scene with sky colour and a key light. Pass { floor:false } or { lights:false } to leave them out. */
export function scene({ bg = 0x8fa4c4, floor = true, lights = true, floorColor = 0x8a8078 } = {}) {
  const s = new THREE.Scene();
  s.background = bg === null ? null : new THREE.Color(bg);
  if (lights) {
    const sun = new THREE.DirectionalLight(0xfff0dd, 2.2); sun.position.set(3, 6, 4); s.add(sun);
    s.add(new THREE.HemisphereLight(0xbfd4ff, 0x4a3a30, 0.8));
  }
  if (floor) {
    const f = new THREE.Mesh(new THREE.PlaneGeometry(40, 40), new THREE.MeshStandardMaterial({ color: floorColor, roughness: 0.95 }));
    f.rotation.x = -Math.PI / 2; f.name = 'floor'; s.add(f);
  }
  return s;
}

export function mesh(geo, color = 0xc8553d, o = {}) {
  return new THREE.Mesh(geo, new THREE.MeshStandardMaterial({ color, roughness: 0.6, ...o }));
}

export function at(obj, x, y, z) { obj.position.set(x, y, z); return obj; }

/** Seeded random numbers (same seed = same picture, on every frame and every machine). */
export function rand(seed = 1) {
  let a = seed >>> 0;
  return () => { a = (a + 0x6d2b79f5) | 0; let t = Math.imul(a ^ (a >>> 15), 1 | a); t = (t + Math.imul(t ^ (t >>> 7), 61 | t)) ^ t; return ((t ^ (t >>> 14)) >>> 0) / 4294967296; };
}

export function dataTexture(size, fn, { srgb = false, repeat = 1 } = {}) {
  const d = new Uint8Array(size * size * 4);
  for (let y = 0; y < size; y++) for (let x = 0; x < size; x++) {
    const c = fn(x / size, y / size);
    d.set([c[0] * 255, c[1] * 255, c[2] * 255, 255], (y * size + x) * 4);
  }
  const t = new THREE.DataTexture(d, size, size);
  t.wrapS = t.wrapT = THREE.RepeatWrapping; t.repeat.set(repeat, repeat);
  t.magFilter = THREE.LinearFilter; t.minFilter = THREE.LinearMipmapLinearFilter; t.generateMipmaps = true;
  if (srgb) t.colorSpace = THREE.SRGBColorSpace;
  t.needsUpdate = true;
  return t;
}

const QUAD_VERT = 'varying vec2 vUv; void main(){ vUv = uv; gl_Position = vec4(position.xy, 0.0, 1.0); }';

/** A full-screen shader pass. quad.render(renderer, target) draws it. */
export function quad(fragmentShader, uniforms = {}) {
  const material = new THREE.ShaderMaterial({ vertexShader: QUAD_VERT, fragmentShader: 'varying vec2 vUv;\n' + fragmentShader, uniforms, depthTest: false, depthWrite: false });
  const s = new THREE.Scene(), m = new THREE.Mesh(new THREE.PlaneGeometry(2, 2), material), c = new THREE.OrthographicCamera(-1, 1, 1, -1, 0, 1);
  m.frustumCulled = false; s.add(m);
  return { material, uniforms: material.uniforms, render(r, target = null) { r.setRenderTarget(target); r.render(s, c); r.setRenderTarget(null); } };
}

/** HDR colour + depth target. Post effects read .texture and .depthTexture. */
export function target(w, h, { samples = 0 } = {}) {
  const t = new THREE.WebGLRenderTarget(w, h, { type: THREE.HalfFloatType, samples });
  t.depthTexture = new THREE.DepthTexture(w, h);
  return t;
}

/** Linear HDR -> screen. Every custom post shader must end with this (or with OutputPass), or colours look dark. */
export const TO_SCREEN = `
vec3 aces(vec3 x){ return clamp((x*(2.51*x+0.03))/(x*(2.43*x+0.59)+0.14), 0.0, 1.0); }
vec3 toSRGB(vec3 c){ return mix(c*12.92, 1.055*pow(max(c,0.0), vec3(1.0/2.4))-0.055, step(0.0031308, c)); }
`;

/** Render scene to an HDR target, then run one post shader over it. */
export function post(env, sc, cam, frag, uniforms = {}) {
  const rt = target(env.W, env.H);
  const q = quad(frag, { tColor: { value: rt.texture }, tDepth: { value: rt.depthTexture }, res: { value: new THREE.Vector2(env.W, env.H) },
    near: { value: cam.near }, far: { value: cam.far }, ...uniforms });
  return () => { env.renderer.setRenderTarget(rt); env.renderer.clear(); env.renderer.render(sc, cam); q.render(env.renderer, null); };
}

/** View-space distance from a perspective depth value. */
export const LINEAR_DEPTH = `
uniform sampler2D tDepth; uniform float near, far;
float viewZ(vec2 uv){ float d = texture2D(tDepth, uv).x; return (near*far)/(far - d*(far-near)); }
`;

export function meanDiff(a, b) {
  let s = 0, n = 0;
  for (let i = 0; i < a.length; i += 16) { s += Math.abs(a[i] - b[i]) + Math.abs(a[i + 1] - b[i + 1]) + Math.abs(a[i + 2] - b[i + 2]); n += 3; }
  return s / n;
}
````

**File `src/fx/_gallery.js`, part 1 of 1**

<!-- file: src/fx/_gallery.js part 1/1 -->
````js
// @ts-check
/** Runs every technique twice (off / on), measures the cost, checks it did something, and draws "off | on" tiles. */
import { THREE, meanDiff } from './_lab.js';

const FAMILIES = ['terrain', 'atmosphere', 'light', 'materials', 'post', 'particles', 'geometry', 'motion'];
const W = 540, H = 960;
const canvas = /** @type {HTMLCanvasElement} */ (document.getElementById('cv'));
canvas.width = W; canvas.height = H;
const renderer = new THREE.WebGLRenderer({ canvas, antialias: true, preserveDrawingBuffer: true });
renderer.setSize(W, H, false);
const list = [];
const errors = [];
const realError = console.error; console.error = (...a) => { errors.push(a.join(' ').slice(0, 300)); realError(...a); };

function reset() {
  renderer.setRenderTarget(null); renderer.toneMapping = THREE.NoToneMapping; renderer.toneMappingExposure = 1;
  renderer.shadowMap.enabled = false; renderer.shadowMap.type = THREE.PCFShadowMap; renderer.localClippingEnabled = false;
  renderer.autoClear = true; renderer.setClearColor(0x000000, 1); renderer.setScissorTest(false); renderer.setViewport(0, 0, W, H);
}

function draw(entry, on) {
  reset();
  const env = { THREE, renderer, W, H };
  const d = entry.demo(env, on);
  const frame = () => (d.render ? d.render() : renderer.render(d.scene, d.camera));
  frame(); // first call compiles shaders
  const gl = renderer.getContext(), px = new Uint8Array(4), t0 = performance.now();
  frame(); gl.readPixels(0, 0, 1, 1, gl.RGBA, gl.UNSIGNED_BYTE, px);
  const ms = performance.now() - t0;
  const full = new Uint8Array(W * H * 4); gl.readPixels(0, 0, W, H, gl.RGBA, gl.UNSIGNED_BYTE, full);
  return { ms, full, info: { ...renderer.info.render } };
}

const api = {
  ready: false, bootError: null,
  names: () => list.map((e) => e.id),
  /** Render one technique and return its result row plus a 2-up tile. */
  run(id) {
    const entry = list.find((e) => e.id === id);
    const tile = document.createElement('canvas'); tile.width = 360; tile.height = 340;
    const g = tile.getContext('2d');
    try {
      errors.length = 0;
      const off = draw(entry, false); g.drawImage(canvas, 0, 20, 180, 320);
      const on = draw(entry, true); g.drawImage(canvas, 180, 20, 180, 320);
      const diff = meanDiff(off.full, on.full);
      const check = entry.check ? entry.check({ THREE, renderer, W, H, off, on }) : null;
      const visible = entry.sameImage ? true : diff > 0.4;
      const ok = visible && (!check || check.ok) && errors.length === 0;
      g.fillStyle = ok ? '#123' : '#700'; g.fillRect(0, 0, 360, 20); g.fillStyle = '#fff'; g.font = '13px sans-serif';
      g.fillText(`${entry.id} ${entry.name}  (off | on)`, 4, 14);
      return { id, name: entry.name, ok, diff: +diff.toFixed(2), msOff: Math.round(off.ms), msOn: Math.round(on.ms), check: check ? check.value : null, errors: errors.slice(0, 2), tile: tile.toDataURL('image/jpeg', 0.85) };
    } catch (e) {
      return { id, name: entry.name, ok: false, errors: [String(e && e.stack || e).slice(0, 400)] };
    }
  },
  /** Stack tiles into one contact sheet. */
  async sheet(urls, cols = 6) {
    const c = document.createElement('canvas'); c.width = cols * 360; c.height = Math.ceil(urls.length / cols) * 340;
    const g = c.getContext('2d');
    for (let i = 0; i < urls.length; i++) { const im = new Image(); im.src = urls[i]; await im.decode(); g.drawImage(im, (i % cols) * 360, Math.floor(i / cols) * 340); }
    return c.toDataURL('image/jpeg', 0.85);
  },
};
window['GALLERY'] = api;

try {
  const only = new URLSearchParams(location.search).get('only');
  for (const f of only ? only.split(',') : FAMILIES) list.push(...(await import(`./${f}.js`)).default);
  list.sort((a, b) => a.id.localeCompare(b.id));
  api.ready = true;
} catch (e) { api.bootError = String(e && e.stack || e); }
````

**File `src/fx/terrain.js`, part 1 of 21**

<!-- file: src/fx/terrain.js part 1/21 -->
````js
// @ts-check
import { THREE, scene, camera, mesh, at, rand, dataTexture } from './_lab.js';

````

**File `src/fx/terrain.js`, part 3 of 21**

<!-- file: src/fx/terrain.js part 3/21 -->
````js

/** n*n height array from fbm. */
export function makeHeights(n, seed = 3, amp = 1.6) {
  const h = new Float32Array(n * n);
  for (let y = 0; y < n; y++) for (let x = 0; x < n; x++) h[y * n + x] = amp * Math.pow(fbm(x / n * 4, y / n * 4, 5, seed), 1.6);
  return h;
}

export function heightMesh(h, n, size = 8, colorFn = null, segStep = 1) {
  const m = Math.floor((n - 1) / segStep) + 1, g = new THREE.PlaneGeometry(size, size, m - 1, m - 1);
  g.rotateX(-Math.PI / 2);
  const p = g.attributes.position, col = new Float32Array(p.count * 3), c = new THREE.Color();
  for (let j = 0; j < m; j++) for (let i = 0; i < m; i++) {
    const k = j * m + i; p.setY(k, h[(j * segStep) * n + i * segStep]);
  }
  g.computeVertexNormals();
  for (let k = 0; k < p.count; k++) {
    colorFn ? colorFn(c, p.getX(k), p.getY(k), p.getZ(k), g.attributes.normal.getY(k)) : c.set(0x9b8b6a);
    col.set([c.r, c.g, c.b], k * 3);
  }
  g.setAttribute('color', new THREE.BufferAttribute(col, 3));
  return new THREE.Mesh(g, new THREE.MeshStandardMaterial({ vertexColors: true, roughness: 0.95 }));
}

````

**File `src/fx/terrain.js`, part 5 of 21**

<!-- file: src/fx/terrain.js part 5/21 -->
````js

````

**File `src/fx/terrain.js`, part 7 of 21**

<!-- file: src/fx/terrain.js part 7/21 -->
````js

````

**File `src/fx/terrain.js`, part 9 of 21**

<!-- file: src/fx/terrain.js part 9/21 -->
````js

````

**File `src/fx/terrain.js`, part 11 of 21**

<!-- file: src/fx/terrain.js part 11/21 -->
````js

````

**File `src/fx/terrain.js`, part 13 of 21**

<!-- file: src/fx/terrain.js part 13/21 -->
````js

````

**File `src/fx/terrain.js`, part 15 of 21**

<!-- file: src/fx/terrain.js part 15/21 -->
````js

````

**File `src/fx/terrain.js`, part 17 of 21**

<!-- file: src/fx/terrain.js part 17/21 -->
````js

````

**File `src/fx/terrain.js`, part 19 of 21**

<!-- file: src/fx/terrain.js part 19/21 -->
````js

````

**File `src/fx/terrain.js`, part 21 of 21**

<!-- file: src/fx/terrain.js part 21/21 -->
````js

const tex = (base, amp, seed) => dataTexture(128, (u, v) => { const k = (fbm(u * 12, v * 12, 4, seed) - 0.5) * amp; return base.map((c) => Math.min(1, Math.max(0, c + k))); }, { srgb: true });
const terrainCam = () => camera([0, 4.4, 7.2], [0, 0.4, 0], 46);
function terrainDemo(build) {
  const s = scene({ floor: false, lights: false });
  const sun = new THREE.DirectionalLight(0xfff0dd, 3); sun.position.set(-4, 3, 1); s.add(sun, new THREE.HemisphereLight(0x9ab8ff, 0x302820, 0.6));
  s.add(build()); return { scene: s, camera: terrainCam() };
}
const sum = (a) => a.reduce((x, y) => x + y, 0);
const maxStep = (h, n) => { let m = 0; for (let y = 1; y < n - 1; y++) for (let x = 1; x < n - 2; x++) m += Math.max(0, Math.abs(h[y * n + x] - h[y * n + x + 1]) - 0.035); return m; };

export default [
  { id: 'T01', name: 'Hydraulic Erosion', demo: (_e, on) => terrainDemo(() => { const h = makeHeights(128); if (on) hydraulicErosion(h, 128, { drops: 30000 }); return heightMesh(h, 128); }),
    check: () => { const h = hydraulicErosion(makeHeights(64), 64, { drops: 4000 }); const ok = h.every(Number.isFinite); return { ok, value: `finite=${ok} mass ${(sum(h) / sum(makeHeights(64))).toFixed(3)}` }; } },
  { id: 'T02', name: 'Geometry Clipmaps', demo: (_e, on) => {
    const s = scene({ floor: false }), cam = camera([0, 2.2, 4], [0, 0.2, -1.5], 50), at0 = (x, z) => fbm(x * 0.5 + 9, z * 0.5 + 9, 5, 4) * 1.4 - 0.4;
    s.add(clipmap(at0, cam.position, on ? { levels: 5 } : { levels: 1 })); return { scene: s, camera: cam };
  } },
  { id: 'T03', name: 'Texture Splatting', demo: (_e, on) => terrainDemo(() => {
    const h = makeHeights(96), m = heightMesh(h, 96);
    if (on) m.material = splatMaterial([tex([0.76, 0.66, 0.45], 0.3, 1), tex([0.28, 0.45, 0.2], 0.4, 2), tex([0.42, 0.4, 0.4], 0.5, 3)]);
    return m;
  }) },
  { id: 'T13', name: 'Strata Noise', demo: (_e, on) => terrainDemo(() => heightMesh(makeHeights(128, 5, 2.4), 128, 8, on ? (c, x, y, z) => strataColor(c, x, y, z) : null)) },
  { id: 'T49', name: 'LOD', sameImage: true, demo: (_e, on) => {
    const s = scene(), m = new THREE.MeshStandardMaterial({ color: 0x5aa06a, flatShading: true });
    for (let i = 0; i < 60; i++) { const o = on ? makeLOD(m) : new THREE.Mesh(new THREE.IcosahedronGeometry(0.4, 4), m); o.position.set((i % 6 - 2.5) * 1.1, 0.4, -Math.floor(i / 6) * 2.4); s.add(o); }
    return { scene: s, camera: camera([0, 2.5, 5], [0, 0, -5], 55) };
  }, check: ({ off, on }) => ({ ok: on.info.triangles < off.info.triangles * 0.6, value: `triangles ${off.info.triangles} -> ${on.info.triangles}` }) },
  { id: 'T60', name: 'Procedural Noise', demo: (_e, on) => terrainDemo(() => {
    const n = 96, h = new Float32Array(n * n);
    for (let y = 0; y < n; y++) for (let x = 0; x < n; x++) h[y * n + x] = 1.6 * (on ? fbm(x / n * 5, y / n * 5, 5, 2) : noise2(x / n * 5, y / n * 5, 2));
    return heightMesh(h, n);
  }), check: () => ({ ok: fbm(1.3, 2.7, 5, 2) === fbm(1.3, 2.7, 5, 2), value: 'same seed -> same value' }) },
  { id: 'T65', name: 'Thermal Erosion', demo: (_e, on) => terrainDemo(() => { const h = makeHeights(128, 3, 2.6); if (on) thermalErosion(h, 128, { iterations: 80, talus: 0.02 }); return heightMesh(h, 128); }),
    check: () => { const a = makeHeights(64, 3, 2.6), b = thermalErosion(a.slice(), 64); return { ok: maxStep(b, 64) < maxStep(a, 64) && Math.abs(sum(a) - sum(b)) < 0.5, value: `steepness ${maxStep(a, 64).toFixed(1)} -> ${maxStep(b, 64).toFixed(1)}` }; } },
  { id: 'T66', name: 'Subdivision Surface', demo: (_e, on) => {
    const s = scene(); let g = new THREE.BoxGeometry(1.4, 2, 1.4); if (on) g = loopSubdivide(loopSubdivide(loopSubdivide(g)));
    s.add(at(mesh(g, 0x6a8fd0, { flatShading: !on }), 0, 1.3, 0)); return { scene: s, camera: camera([2.2, 2.4, 4.6], [0, 1.1, 0]) };
  }, check: () => { const g = loopSubdivide(new THREE.BoxGeometry()); return { ok: g.index.count === 12 * 4 * 3, value: `12 -> ${g.index.count / 3} triangles` }; } },
  { id: 'T67', name: 'Displacement Mapping', demo: (_e, on) => {
    const s = scene(); let g = new THREE.SphereGeometry(1.1, 192, 128);
    if (on) g = displace(g, (v) => fbm(v.x * 3 + 5, v.y * 3 + v.z * 2, 5, 8) - 0.5, 0.55);
    s.add(at(mesh(g, 0xb08060), 0, 1.3, 0)); return { scene: s, camera: camera([0, 2, 5], [0, 1.2, 0]) };
  } },
  { id: 'T68', name: 'Tessellation', demo: (_e, on) => {
    const s = scene(), bump = (v) => Math.sin(v.x * 7) * Math.sin(v.y * 7) * Math.sin(v.z * 7);
    let g = new THREE.IcosahedronGeometry(1.1, 1); if (on) g = tessellate(g, 4);
    const p = g.attributes.position, v = new THREE.Vector3();
    for (let i = 0; i < p.count; i++) { v.fromBufferAttribute(p, i); v.multiplyScalar(1 + bump(v) * 0.14); p.setXYZ(i, v.x, v.y, v.z); }
    g.computeVertexNormals(); s.add(at(mesh(g, 0xc0a040, { flatShading: true }), 0, 1.3, 0)); return { scene: s, camera: camera([0, 2, 5], [0, 1.2, 0]) };
  }, check: () => { const n = tessellate(new THREE.BoxGeometry(), 2).attributes.position.count / 3; return { ok: n === 192, value: `12 -> ${n} triangles` }; } },
];
````

**File `src/fx/atmosphere.js`, part 1 of 21**

<!-- file: src/fx/atmosphere.js part 1/21 -->
````js
// @ts-check
import { THREE, scene, camera, mesh, at, rand, quad, target, post, TO_SCREEN, LINEAR_DEPTH } from './_lab.js';

````

**File `src/fx/atmosphere.js`, part 3 of 21**

<!-- file: src/fx/atmosphere.js part 3/21 -->
````js

````

**File `src/fx/atmosphere.js`, part 5 of 21**

<!-- file: src/fx/atmosphere.js part 5/21 -->
````js

````

**File `src/fx/atmosphere.js`, part 7 of 21**

<!-- file: src/fx/atmosphere.js part 7/21 -->
````js

````

**File `src/fx/atmosphere.js`, part 9 of 21**

<!-- file: src/fx/atmosphere.js part 9/21 -->
````js

````

**File `src/fx/atmosphere.js`, part 11 of 21**

<!-- file: src/fx/atmosphere.js part 11/21 -->
````js

````

**File `src/fx/atmosphere.js`, part 13 of 21**

<!-- file: src/fx/atmosphere.js part 13/21 -->
````js

````

**File `src/fx/atmosphere.js`, part 15 of 21**

<!-- file: src/fx/atmosphere.js part 15/21 -->
````js

````

**File `src/fx/atmosphere.js`, part 17 of 21**

<!-- file: src/fx/atmosphere.js part 17/21 -->
````js

````

**File `src/fx/atmosphere.js`, part 19 of 21**

<!-- file: src/fx/atmosphere.js part 19/21 -->
````js

````

**File `src/fx/atmosphere.js`, part 21 of 21**

<!-- file: src/fx/atmosphere.js part 21/21 -->
````js

function pillars(sc, color = 0x8a6a55, n = 14, seed = 4) {
  const R = rand(seed);
  for (let i = 0; i < n; i++) {
    const h = 1 + R() * 2.4, x = (i % 2 ? 1 : -1) * (0.8 + R() * 2.2), z = -i * 2 + 1;
    sc.add(at(mesh(new THREE.BoxGeometry(0.6, h, 0.6), color), x, h / 2, z));
  }
}
const cam0 = () => camera([0, 1.8, 6], [0, 1.6, -4], 50);

export default [
  { id: 'T04', name: 'Rayleigh Scattering', demo: (_e, on) => {
    const s = scene({ bg: 0x5577aa }); pillars(s, 0x554038, 8);
    if (on) s.add(skyDome({ sunDir: new THREE.Vector3(0.15, 0.08, -1), mie: 0.6 }));
    return { scene: s, camera: cam0() };
  } },
  { id: 'T06', name: 'Crepuscular Rays', demo: (env, on) => {
    const s = scene({ bg: 0x2a3050 }), c = camera([0, 1.4, 6], [0, 2.2, 0], 50);
    for (let i = -4; i <= 4; i++) s.add(at(mesh(new THREE.BoxGeometry(0.34, 5, 0.3), 0x241a18), i * 0.62, 2.5, 0));
    const sun = new THREE.Vector3(0.2, 4.2, -12).project(c);
    return { render: post(env, s, c, GODRAY_FRAG, { sun: { value: new THREE.Vector2(sun.x / 2 + 0.5, sun.y / 2 + 0.5) }, strength: { value: on ? 1.6 : 0 } }) };
  } },
  { id: 'T15', name: 'Moonlight', demo: (_e, on) => {
    const s = scene(on ? { lights: false } : {}); pillars(s); if (on) moonlight(s, new THREE.Vector3(-2, 6, -14));
    return { scene: s, camera: cam0() };
  } },
  { id: 'T20', name: 'Heat Haze', demo: (env, on) => {
    const s = scene(); pillars(s, 0x604030);
    return { render: post(env, s, cam0(), HAZE_FRAG, { t: { value: 1.3 }, amount: { value: on ? 0.016 : 0 }, top: { value: 0.6 } }) };
  } },
  { id: 'T28', name: 'Atmospheric Fog', demo: (_e, on) => {
    const s = scene(); pillars(s);
    if (on) s.traverse((o) => { if (o['isMesh']) heightFog(o['material']); });
    return { scene: s, camera: camera([0, 3, 7], [0, 0.8, -6], 50) };
  } },
  { id: 'T34', name: 'Atmospheric Perspective', demo: (_e, on) => {
    const s = new THREE.Scene(); s.background = new THREE.Color(0x9fc0e8);
    for (let i = 7; i >= 0; i--) {
      const d = i * 6, shape = new THREE.Shape(); shape.moveTo(-14, -6);
      for (let x = -14; x <= 14; x += 0.5) shape.lineTo(x, Math.sin(x * 0.7 + i * 2) * 0.6 + Math.sin(x * 0.23 + i) * 0.9 + i * 0.85 - 1.2);
      shape.lineTo(14, -6);
      const m = new THREE.Mesh(new THREE.ShapeGeometry(shape), new THREE.MeshBasicMaterial({ color: on ? aerialTint(0x1f3a2a, d, 0x9fc0e8, 20) : new THREE.Color(0x1f3a2a) }));
      m.position.z = -d * 0.2; s.add(m);
    }
    return { scene: s, camera: camera([0, 1.5, 14], [0, 1.5, 0], 50) };
  } },
  { id: 'T40', name: 'Volumetric Light', demo: (_e, on) => {
    const s = scene({ bg: 0x0c0c16 }); s.children.forEach((o) => { if (o['isLight']) o['intensity'] *= 0.25; });
    s.add(at(mesh(new THREE.SphereGeometry(0.5, 32, 16)), 0, 0.5, 0));
    if (on) s.add(lightBeam());
    return { scene: s, camera: camera([0, 2.6, 8], [0, 2, 0], 45) };
  } },
  { id: 'T47', name: 'HDRI Skybox', demo: (env, on) => {
    const s = scene({ lights: !on }); s.add(at(mesh(new THREE.SphereGeometry(1, 48, 32), 0xffffff, { metalness: 1, roughness: 0.15 }), 0, 1.2, 0));
    if (on) { const sky = hdriSky(env.renderer); s.background = sky.background; s.environment = sky.environment; env.renderer.toneMapping = THREE.ACESFilmicToneMapping; }
    return { scene: s, camera: camera([0, 1.8, 5], [0, 1.4, 0], 50) };
  } },
  { id: 'T48', name: 'Exponential Fog', demo: (_e, on) => { const s = scene(); pillars(s); if (on) expFog(s); return { scene: s, camera: cam0() }; } },
  { id: 'T64', name: 'Mie Scattering', demo: (_e, on) => {
    const s = scene({ bg: 0x101830 }); s.children.forEach((o) => { if (o['isLight']) o['intensity'] *= 0.3; }); pillars(s);
    const p = new THREE.Vector3(0, 2.6, -2); s.add(at(mesh(new THREE.SphereGeometry(0.16, 16, 12), 0xfff0d0, { emissive: 0xffe0a0, emissiveIntensity: 2 }), p.x, p.y, p.z));
    if (on) s.add(mieHalo(p, 0xffd8a0, 5, 0.7, 1.4));
    return { scene: s, camera: cam0() };
  }, check: () => ({ ok: miePhase(1) > miePhase(0) && miePhase(0) > miePhase(-1), value: 'forward > side > back' }) },
];
````

**File `src/fx/light.js`, part 1 of 25**

<!-- file: src/fx/light.js part 1/25 -->
````js
// @ts-check
import { THREE, scene, camera, mesh, at, rand, quad, target, post, dataTexture, TO_SCREEN, LINEAR_DEPTH } from './_lab.js';
import { RoomEnvironment } from 'three/addons/environments/RoomEnvironment.js';

````

**File `src/fx/light.js`, part 3 of 25**

<!-- file: src/fx/light.js part 3/25 -->
````js

````

**File `src/fx/light.js`, part 5 of 25**

<!-- file: src/fx/light.js part 5/25 -->
````js

````

**File `src/fx/light.js`, part 7 of 25**

<!-- file: src/fx/light.js part 7/25 -->
````js

````

**File `src/fx/light.js`, part 9 of 25**

<!-- file: src/fx/light.js part 9/25 -->
````js

````

**File `src/fx/light.js`, part 11 of 25**

<!-- file: src/fx/light.js part 11/25 -->
````js

````

**File `src/fx/light.js`, part 13 of 25**

<!-- file: src/fx/light.js part 13/25 -->
````js

````

**File `src/fx/light.js`, part 15 of 25**

<!-- file: src/fx/light.js part 15/25 -->
````js

````

**File `src/fx/light.js`, part 17 of 25**

<!-- file: src/fx/light.js part 17/25 -->
````js

````

**File `src/fx/light.js`, part 19 of 25**

<!-- file: src/fx/light.js part 19/25 -->
````js

````

**File `src/fx/light.js`, part 21 of 25**

<!-- file: src/fx/light.js part 21/25 -->
````js

````

**File `src/fx/light.js`, part 23 of 25**

<!-- file: src/fx/light.js part 23/25 -->
````js

````

**File `src/fx/light.js`, part 25 of 25**

<!-- file: src/fx/light.js part 25/25 -->
````js

function stage(extra = {}) {
  const s = scene({ lights: false, ...extra });
  s.add(at(mesh(new THREE.TorusKnotGeometry(0.55, 0.2, 128, 24), 0xc8553d, { roughness: 0.4 }), 0, 1.25, 0));
  s.add(at(mesh(new THREE.BoxGeometry(0.7, 0.7, 0.7), 0x4f7fc0), -1.1, 0.35, 0.6), at(mesh(new THREE.SphereGeometry(0.4, 32, 16), 0xd9b04a), 1.1, 0.4, 0.8));
  return s;
}
const cam = () => camera([0, 3, 6], [0, 0.8, 0], 40);
const hemi = (i = 0.6) => new THREE.HemisphereLight(0xbfd4ff, 0x3a3030, i);

function shadowDemo(env, on, soft) {
  const s = stage(), sun = sunLight(40, 40); s.add(sun, hemi());
  if (on || soft) enableShadows(env.renderer, s, sun, { box: 3, mapSize: 1024 });
  if (soft && on) softShadows(env.renderer, sun, 9);
  return { scene: s, camera: cam() };
}

export default [
  { id: 'T05', name: 'Image-Based Lighting', demo: (env, on) => {
    const s = stage({ bg: 0x202028 }); s.add(hemi(0.2));
    s.traverse((o) => { if (o['isMesh']) { o['material'].metalness = 0.7; o['material'].roughness = 0.25; } });
    if (on) roomIBL(env.renderer, s, 0.9);
    return { scene: s, camera: cam() };
  } },
  { id: 'T17', name: 'Blackbody Color', demo: (_e, on) => {
    const s = scene({ lights: false, bg: 0x101010 });
    [1800, 2700, 4000, 6500, 12000].forEach((k, i) => s.add(at(new THREE.Mesh(new THREE.SphereGeometry(0.36, 32, 16), new THREE.MeshBasicMaterial({ color: on ? blackbody(k) : 0xffffff })), (i % 2) * 0.9 - 0.45, 2.6 - i * 0.55, 0)));
    return { scene: s, camera: camera([0, 1.5, 6], [0, 1.5, 0]) };
  }, check: () => { const w = blackbody(1800), c = blackbody(12000); return { ok: w.r > w.b && c.b > c.r, value: '1800K warm, 12000K cool' }; } },
  { id: 'T18', name: 'Inverse Square Falloff', demo: (_e, on) => {
    const s = stage({ bg: 0x08080c }); s.add(hemi(0.08));
    const l = lamp(new THREE.Vector3(-1.6, 1.8, 1), { candela: 14 }); if (!on) l.decay = 0, l.intensity = 2; s.add(l);
    return { scene: s, camera: cam() };
  }, check: () => ({ ok: Math.abs(irradiance(12, 1) / irradiance(12, 2) - 4) < 1e-9, value: '2x distance = 1/4 light' }) },
  { id: 'T19', name: 'Flicker Noise', demo: (_e, on) => {
    const s = stage({ bg: 0x0a0806 }); s.add(hemi(0.1));
    const l = lamp(new THREE.Vector3(0.6, 1.8, 1.4), { kelvin: 1900, candela: 14 * (on ? flicker(0.42, 1) : 1) }); s.add(l);
    return { scene: s, camera: cam() };
  }, check: () => ({ ok: flicker(1.234, 2) === flicker(1.234, 2) && flicker(1, 2) !== flicker(1.2, 2), value: 'deterministic' }) },
  { id: 'T21', name: 'Eye Adaptation', demo: (env, on) => {
    const s = stage({ bg: 0x05060a }); const l = sunLight(30, 45, 0x8090c0, 0.25); s.add(l);
    const curve = adaptationCurve((t) => (t < 0.5 ? 0.5 : 0.05), 3);
    return { scene: s, camera: cam(), render: () => { env.renderer.toneMapping = THREE.ACESFilmicToneMapping; env.renderer.toneMappingExposure = on ? curve(2.5) : curve(0.45); env.renderer.render(s, cam()); } };
  }, check: () => { const c = adaptationCurve((t) => (t < 0.5 ? 0.5 : 0.05), 3); return { ok: c(0.6) < c(1.5) && c(1.5) < c(2.9), value: `exposure ${c(0.5).toFixed(2)} -> ${c(1.5).toFixed(2)} -> ${c(2.9).toFixed(2)}` }; } },
  { id: 'T25', name: 'Soft Shadows', sameImage: true, demo: (env, on) => shadowDemo(env, on, true), check: ({ off, on }) => {
    let n = 0; for (let i = 0; i < on.full.length; i += 4) if (Math.abs(on.full[i] - off.full[i]) > 6) n++;
    return { ok: n > 500, value: `${n} shadow-edge pixels softened` };
  } },
  { id: 'T39', name: 'Rim Lighting', demo: (_e, on) => { const s = stage({ bg: 0x10121c }); s.add(sunLight(30, 35, 0xffe0c0, 0.9), hemi(0.25)); if (on) s.add(rimLight(0, 0x80b0ff, 6)); return { scene: s, camera: cam() }; } },
  { id: 'T44', name: 'Ambient Occlusion', demo: (env, on) => {
    const s = stage(); s.add(hemi(2.2));
    s.add(at(mesh(new THREE.BoxGeometry(4, 2, 0.3), 0xd0c8bc), 0, 1, -1.1));
    return { render: post(env, s, cam(), SSAO_FRAG, { radius: { value: 0.45 }, strength: { value: on ? 3 : 0 }, tanHalf: { value: Math.tan(20 * Math.PI / 180) } }) };
  } },
  { id: 'T45', name: 'Directional Light', demo: (_e, on) => { const s = stage(); s.add(hemi(0.5)); if (on) s.add(sunLight(-50, 35)); return { scene: s, camera: cam() }; } },
  { id: 'T46', name: 'Shadows', demo: (env, on) => shadowDemo(env, on, false) },
  { id: 'T62', name: 'Ray Tracing', demo: (env, on) => {
    const q = quad(RAYTRACE_FRAG, { bounces: { value: on ? 2 : 0 }, res: { value: new THREE.Vector2(env.W, env.H) } });
    return { render: () => q.render(env.renderer) };
  } },
  { id: 'T63', name: 'Global Illumination', demo: (env, on) => {
    const s = scene({ lights: false, floorColor: 0xc03828 }); const sun = sunLight(20, 70); s.add(sun, hemi(0.35));
    s.add(at(mesh(new THREE.SphereGeometry(0.8, 48, 32), 0xeeeeee), 0, 1.15, 0), at(mesh(new THREE.BoxGeometry(0.2, 2.4, 2), 0x2a9a50), -1.7, 1.2, 0));
    if (on) bounceLights(s, [{ position: new THREE.Vector3(0, 0.12, 0.5), color: 0xd04030, strength: 2.5 }, { position: new THREE.Vector3(-1.4, 1.1, 0.3), color: 0x30c060, strength: 1.8 }]);
    return { scene: s, camera: cam() };
  } },
];
````

**File `src/fx/materials.js`, part 1 of 27**

<!-- file: src/fx/materials.js part 1/27 -->
````js
// @ts-check
import { THREE, scene, camera, mesh, at, quad, target, post, dataTexture, TO_SCREEN, LINEAR_DEPTH } from './_lab.js';
import { fbm } from './terrain.js';

// #region bricks
/** One brick pattern drives every map, so colour, roughness, bumps and depth always line up. u,v in [0,1). */
export function brick(u, v) {
  const row = Math.floor(v * 8), x = (u * 4 + (row % 2) * 0.5) % 1, y = (v * 8) % 1;
  const edge = Math.min(x, 1 - x) * 0.25, edgeY = Math.min(y, 1 - y) * 0.125;
  const solid = Math.min(1, Math.max(0, (Math.min(edge, edgeY) - 0.006) / 0.012)); // 0 mortar, 1 brick
  return { solid, height: solid * (0.85 + 0.15 * fbm(u * 24, v * 24, 3, 5)), tone: fbm(Math.floor(u * 4 + (row % 2) * 0.5) * 3.1, row * 1.7, 2, 9) };
}
// #endregion

````

**File `src/fx/materials.js`, part 3 of 27**

<!-- file: src/fx/materials.js part 3/27 -->
````js

````

**File `src/fx/materials.js`, part 5 of 27**

<!-- file: src/fx/materials.js part 5/27 -->
````js

````

**File `src/fx/materials.js`, part 7 of 27**

<!-- file: src/fx/materials.js part 7/27 -->
````js

````

**File `src/fx/materials.js`, part 9 of 27**

<!-- file: src/fx/materials.js part 9/27 -->
````js

````

**File `src/fx/materials.js`, part 11 of 27**

<!-- file: src/fx/materials.js part 11/27 -->
````js

````

**File `src/fx/materials.js`, part 13 of 27**

<!-- file: src/fx/materials.js part 13/27 -->
````js

````

**File `src/fx/materials.js`, part 15 of 27**

<!-- file: src/fx/materials.js part 15/27 -->
````js

````

**File `src/fx/materials.js`, part 17 of 27**

<!-- file: src/fx/materials.js part 17/27 -->
````js

````

**File `src/fx/materials.js`, part 19 of 27**

<!-- file: src/fx/materials.js part 19/27 -->
````js

````

**File `src/fx/materials.js`, part 21 of 27**

<!-- file: src/fx/materials.js part 21/27 -->
````js

````

**File `src/fx/materials.js`, part 23 of 27**

<!-- file: src/fx/materials.js part 23/27 -->
````js

````

**File `src/fx/materials.js`, part 25 of 27**

<!-- file: src/fx/materials.js part 25/27 -->
````js

````

**File `src/fx/materials.js`, part 27 of 27**

<!-- file: src/fx/materials.js part 27/27 -->
````js

const cam = () => camera([0, 2.4, 6], [0, 1.1, 0], 40);
function plane(material, w = 2.6, h = 3.4) { const m = new THREE.Mesh(new THREE.PlaneGeometry(w, h), material); m.position.set(0, 1.8, 0); return m; }
function wall(material) { const s = scene(); const m = plane(material); m.rotation.y = -0.45; s.add(m); return { scene: s, camera: camera([0, 1.8, 6], [0, 1.6, 0], 40) }; }
const balls = (make) => { const s = scene(); [0, 1, 2].forEach((i) => s.add(at(new THREE.Mesh(new THREE.SphereGeometry(0.55, 48, 32), make(i)), 0, 0.6 + i * 1.15, 0))); return { scene: s, camera: cam() }; };
const hb = (u, v) => brick(((u % 1) + 1) % 1, ((v % 1) + 1) % 1).height;
const heightTex = () => dataTexture(256, (u, v) => { const h = hb(u, v); return [h, h, h]; });
function reflectStage() {
  const s = scene({ floorColor: 0x303848 }); s.add(at(mesh(new THREE.TorusKnotGeometry(0.5, 0.18, 96, 16), 0xe0663a), 0, 1.1, 0), at(mesh(new THREE.BoxGeometry(0.5, 1.6, 0.5), 0x4a9ad0), -1.2, 0.8, -0.4));
  return s;
}

export default [
  { id: 'T11', name: 'Interior Mapping', demo: (_e, on) => wall(on ? interiorMaterial() : new THREE.MeshStandardMaterial({ color: 0x35507a, roughness: 0.3 })) },
  { id: 'T23', name: 'PBR Textures', demo: (_e, on) => wall(on ? pbrBrickMaterial(1) : new THREE.MeshStandardMaterial({ color: 0x9a4a34 })) },
  { id: 'T24', name: 'Emissive Maps', demo: (_e, on) => { const r = wall(on ? windowMaterial() : new THREE.MeshStandardMaterial({ color: 0x20242f })); r.scene.background = new THREE.Color(0x0a1022); return r; } },
  { id: 'T26', name: 'Planar Reflection', demo: (env, on) => {
    const s = reflectStage(), c = cam();
    if (!on) return { scene: s, camera: c };
    return { render: planarReflection(env.renderer, s, c, /** @type {THREE.Mesh} */ (s.getObjectByName('floor')), env.W, env.H) };
  } },
  { id: 'T27', name: 'Roughness Map', demo: (env, on) => {
    const s = scene(); const floor = /** @type {THREE.Mesh} */ (s.getObjectByName('floor'));
    floor.material = new THREE.MeshStandardMaterial({ color: 0x404450, roughness: on ? 1 : 0.9, roughnessMap: on ? roughnessMap(256, 8) : null });
    const l = new THREE.DirectionalLight(0xffffff, 4); l.position.set(0, 2.2, -5); s.add(l);
    return { scene: s, camera: camera([0, 2.2, 5], [0, 0, -1], 45) };
  } },
  { id: 'T43', name: 'Normal Map', demo: (_e, on) => wall(new THREE.MeshStandardMaterial({ color: 0xb8b0a4, roughness: 0.6, normalMap: on ? normalMap(hb, 256, 10) : null })) },
  { id: 'T52', name: 'Albedo', demo: (_e, on) => wall(new THREE.MeshStandardMaterial({ map: on ? albedoMap() : null, color: on ? 0xffffff : 0x8a8a8a })) },
  { id: 'T53', name: 'Diffuse', demo: (_e, on) => balls(() => (on ? diffuseMaterial(0x4f9fd0) : new THREE.MeshBasicMaterial({ color: 0x4f9fd0 }))),
    check: () => ({ ok: Math.abs(lambert(new THREE.Vector3(0, 1, 0), new THREE.Vector3(0, 0.5, 0.866)) - 0.5) < 1e-3, value: 'cos60 = 0.5' }) },
  { id: 'T54', name: 'Roughness', demo: (_e, on) => balls((i) => roughnessMaterial(0xc04040, on ? [0.08, 0.4, 0.95][2 - i] : 1)) },
  { id: 'T55', name: 'Metallic', demo: (env, on) => { const r = balls(() => (on ? metalMaterial() : roughnessMaterial(0xd9a441, 0.25)));
    const pm = new THREE.PMREMGenerator(env.renderer), room = new THREE.Scene(); room.background = new THREE.Color(0x8090b0);
    room.add(at(new THREE.Mesh(new THREE.BoxGeometry(4, 1, 4), new THREE.MeshBasicMaterial({ color: 0xffffff })), 0, 5, 0), at(new THREE.Mesh(new THREE.BoxGeometry(20, 1, 20), new THREE.MeshBasicMaterial({ color: 0x302820 })), 0, -4, 0));
    r.scene.environment = pm.fromScene(room).texture; return r; } },
  { id: 'T56', name: 'UV Mapping', demo: (_e, on) => {
    const s = scene(); const map = albedoMap(256);
    let g = new THREE.BoxGeometry(2.4, 1, 1.4); if (on) g = boxUV(g, 0.8);
    const m = new THREE.Mesh(g, new THREE.MeshStandardMaterial({ map })); m.position.y = 1.2; m.rotation.y = 0.6; s.add(m);
    return { scene: s, camera: camera([0, 2.6, 4.4], [0, 1.1, 0]) };
  } },
  { id: 'T57', name: 'Screen Space Reflections', demo: (env, on) => {
    const s = reflectStage(), c = cam();
    return { render: post(env, s, c, SSR_FRAG, { amount: { value: on ? 0.7 : 0 }, proj: { value: c.projectionMatrix }, invProj: { value: c.projectionMatrixInverse }, view: { value: c.matrixWorldInverse }, camWorld: { value: c.matrixWorld } }) };
  } },
  { id: 'T61', name: 'Parallax Mapping', demo: (_e, on) => wall(parallaxMaterial(albedoMap(), heightTex(), on ? 0.09 : 0)) },
];
````

**File `src/fx/post.js`, part 1 of 13**

<!-- file: src/fx/post.js part 1/13 -->
````js
// @ts-check
import { THREE, scene, camera, mesh, at, rand, quad, target, post, TO_SCREEN, LINEAR_DEPTH } from './_lab.js';
import { EffectComposer } from 'three/addons/postprocessing/EffectComposer.js';
import { RenderPass } from 'three/addons/postprocessing/RenderPass.js';
import { UnrealBloomPass } from 'three/addons/postprocessing/UnrealBloomPass.js';
import { OutputPass } from 'three/addons/postprocessing/OutputPass.js';

````

**File `src/fx/post.js`, part 3 of 13**

<!-- file: src/fx/post.js part 3/13 -->
````js

````

**File `src/fx/post.js`, part 5 of 13**

<!-- file: src/fx/post.js part 5/13 -->
````js

````

**File `src/fx/post.js`, part 7 of 13**

<!-- file: src/fx/post.js part 7/13 -->
````js

````

**File `src/fx/post.js`, part 9 of 13**

<!-- file: src/fx/post.js part 9/13 -->
````js

````

**File `src/fx/post.js`, part 11 of 13**

<!-- file: src/fx/post.js part 11/13 -->
````js

````

**File `src/fx/post.js`, part 13 of 13**

<!-- file: src/fx/post.js part 13/13 -->
````js

const cam = () => camera([0, 2.6, 7], [0, 1.2, 0], 40);
function glow(bg = 0x0a0c18) {
  const s = scene({ bg });
  [[-1, 2.3, 0xffb040], [0.2, 1.3, 0x40c0ff], [1.1, 2.9, 0xff5070]].forEach(([x, y, c]) => s.add(at(mesh(new THREE.SphereGeometry(0.28, 24, 16), 0x111111, { emissive: c, emissiveIntensity: 4 }), x, y, 0)));
  s.add(at(mesh(new THREE.BoxGeometry(1.2, 0.8, 1.2)), 0, 0.4, 0));
  return s;
}
function depthRow() {
  const s = scene(); const R = rand(5);
  for (let i = 0; i < 16; i++) s.add(at(mesh(new THREE.SphereGeometry(0.34, 32, 16), new THREE.Color().setHSL(R(), 0.6, 0.55).getHex()), (R() - 0.5) * 2.6, 0.34 + R() * 2, 3 - i * 1.3));
  return s;
}

export default [
  { id: 'T30', name: 'Bloom', demo: (env, on) => {
    const s = glow(), c = cam(); env.renderer.toneMapping = THREE.ACESFilmicToneMapping;
    const comp = bloomComposer(env.renderer, s, c, env.W, env.H, { strength: on ? 0.4 : 0, threshold: 0.9 });
    return { render: () => comp.render() };
  } },
  { id: 'T31', name: 'ACES', demo: (env, on) => {
    const s = glow(0x8090c0); s.children.forEach((o) => { if (o['isLight']) o['intensity'] *= 2.4; });
    if (on) useACES(env.renderer);
    return { scene: s, camera: cam() };
  }, check: () => ({ ok: acesFit(0) === 0 && acesFit(10) <= 1 && acesFit(1) > acesFit(0.5), value: `aces(1)=${acesFit(1).toFixed(3)} aces(10)=${acesFit(10).toFixed(3)}` }) },
  { id: 'T32', name: 'Color Script', demo: (env, on) => ({ render: post(env, depthRow(), cam(), GRADE_FRAG, on ? gradeUniforms('loss') : { gain: { value: new THREE.Vector3(1, 1, 1) }, lift: { value: new THREE.Vector3() }, sat: { value: 1 } }) }) },
  { id: 'T51', name: 'Tone Mapping', demo: (env, on) => { const s = depthRow(); s.children.forEach((o) => { if (o['isLight']) o['intensity'] *= 2.5; }); if (on) setToneMapping(env.renderer, 'neutral'); return { scene: s, camera: cam() }; } },
  { id: 'T58', name: 'Motion Blur', demo: (env, on) => {
    const s = scene(), ball = mesh(new THREE.SphereGeometry(0.45, 32, 16), 0xffc040); s.add(ball); const c = cam();
    const drawAt = (t, rt) => { ball.position.set(Math.sin(t * 9) * 1.3, 1.4 + Math.cos(t * 9) * 0.9, 0); env.renderer.setRenderTarget(rt); env.renderer.render(s, c); };
    return { render: () => motionBlur(env.renderer, drawAt, env.W, env.H, 0.2, on ? { samples: 12, shutter: 1 / 12 } : { samples: 1, shutter: 0 }) };
  }, check: ({ off, on }) => { const mean = (a) => { let m = 0; for (let i = 0; i < a.length; i += 4) m += a[i]; return m / (a.length / 4); }; const d = Math.abs(mean(on.full) - mean(off.full)); return { ok: d < 3, value: `brightness unchanged by blur (difference ${d.toFixed(2)})` }; } },
  { id: 'T59', name: 'Depth of Field', demo: (env, on) => {
    const c = cam();
    return { render: post(env, depthRow(), c, DOF_FRAG, { focus: { value: 7 }, aperture: { value: on ? 2.2 : 0 }, maxPx: { value: 26 } }) };
  } },
];
````

**File `src/fx/particles.js`, part 1 of 15**

<!-- file: src/fx/particles.js part 1/15 -->
````js
// @ts-check
import { THREE, scene, camera, mesh, at, rand, dataTexture, TO_SCREEN } from './_lab.js';
import { fbm } from './terrain.js';

export const softDot = () => {
  const t = dataTexture(64, (u, v) => { const a = Math.max(0, 1 - Math.hypot(u - 0.5, v - 0.5) * 2) ** 2; return [a, a, a]; });
  t.wrapS = t.wrapT = THREE.ClampToEdgeWrapping; return t;
};

````

**File `src/fx/particles.js`, part 3 of 15**

<!-- file: src/fx/particles.js part 3/15 -->
````js

````

**File `src/fx/particles.js`, part 5 of 15**

<!-- file: src/fx/particles.js part 5/15 -->
````js

````

**File `src/fx/particles.js`, part 7 of 15**

<!-- file: src/fx/particles.js part 7/15 -->
````js

````

**File `src/fx/particles.js`, part 9 of 15**

<!-- file: src/fx/particles.js part 9/15 -->
````js

````

**File `src/fx/particles.js`, part 11 of 15**

<!-- file: src/fx/particles.js part 11/15 -->
````js

````

**File `src/fx/particles.js`, part 13 of 15**

<!-- file: src/fx/particles.js part 13/15 -->
````js

````

**File `src/fx/particles.js`, part 15 of 15**

<!-- file: src/fx/particles.js part 15/15 -->
````js

const cam = () => camera([0, 2, 7], [0, 1.4, 0], 40);
const dark = () => scene({ bg: 0x0b0d18, floorColor: 0x302a28 });
const sky = () => scene({ bg: 0x3a6ab0, floor: false });
function jet(body = 0xd8dce4) {
  const g = new THREE.Group();
  const f = mesh(new THREE.CapsuleGeometry(0.22, 1.9, 8, 24), body, { metalness: 0.4 }); f.rotation.x = Math.PI / 2;
  g.add(f, mesh(new THREE.BoxGeometry(2.6, 0.06, 0.55), body), at(mesh(new THREE.BoxGeometry(0.06, 0.55, 0.4), body), 0, 0.3, 0.9));
  return g;
}

export default [
  { id: 'T07', name: 'Wingtip Vortices', demo: (_e, on) => { const s = sky(); s.add(jet()); if (on) s.add(wingtipVortices()); return { scene: s, camera: camera([4.5, 2.2, 3], [0, 0, 2], 55) }; } },
  { id: 'T08', name: 'Shock Diamonds', demo: (_e, on) => {
    const s = dark(); s.add(at(mesh(new THREE.CylinderGeometry(0.34, 0.26, 0.9, 32), 0x9aa0a8, { metalness: 0.5 }), 0, 4.2, 0));
    if (on) { const d = shockDiamonds(); d.group.position.y = 3.75; d.update(0.3); s.add(d.group); }
    return { scene: s, camera: cam() };
  } },
  { id: 'T09', name: 'Vapor Cone', demo: (_e, on) => {
    const s = sky(); const j = jet(); j.rotation.y = Math.PI / 2; s.add(j);
    if (on) { const c = vaporCone(); c.mesh.rotation.z = -Math.PI / 2; c.mesh.position.x = 0.3; c.update(0.4, 0.98); s.add(c.mesh); }
    return { scene: s, camera: camera([0.5, 1.2, 6], [0, 0, 0], 40) };
  } },
  { id: 'T29', name: 'GPU Particles', demo: (_e, on) => { const s = dark(); if (on) { const p = gpuParticles(); p.update(2); s.add(p.points); } return { scene: s, camera: cam() }; } },
  { id: 'T41', name: 'Particle Systems', demo: (_e, on) => { const s = dark(); s.add(at(mesh(new THREE.TorusGeometry(0.4, 0.1, 12, 24), 0x555555), 0, 0.1, 0)).children; if (on) { const f = campfire(); f.update(5); s.add(f.group); } return { scene: s, camera: cam() }; } },
  { id: 'T69', name: 'Particle System', demo: (_e, on) => {
    const s = dark(); if (on) { const e = emitter({ count: 260, origin: [0, 0.2, 0], velocity: [0, 3.6, 0], spread: [1, 0.8, 1], gravity: -3.2, size: 0.12, life: 1.8 }); e.update(4); s.add(e.group); }
    return { scene: s, camera: cam() };
  }, check: () => { const a = emitter(), b = emitter(); a.update(2); b.update(0.4); b.update(2); const same = a.group.children.every((c, i) => c.position.distanceTo(b.group.children[i].position) < 1e-9); return { ok: same, value: 'same t -> same picture, any order' }; } },
  { id: 'T70', name: 'Fluid Simulation', demo: (_e, on) => {
    const s = dark(), sim = fluid2D(64), t = fluidTexture(sim);
    if (on) for (let i = 0; i < 45; i++) sim.step(1);
    t.update();
    s.add(at(new THREE.Mesh(new THREE.PlaneGeometry(3, 3), new THREE.MeshBasicMaterial({ map: t.tex, transparent: true, depthWrite: false })), 0, 1.6, 0));
    return { scene: s, camera: cam() };
  }, check: () => { const sim = fluid2D(48); for (let i = 0; i < 25; i++) sim.step(1); let top = 0; for (let i = 48 * 14; i < sim.density.length; i++) top += sim.density[i]; return { ok: top > 1 && sim.density.every(Number.isFinite), value: `smoke risen ${top.toFixed(1)}` }; } },
];
````

**File `src/fx/geometry.js`, part 1 of 15**

<!-- file: src/fx/geometry.js part 1/15 -->
````js
// @ts-check
import { THREE, scene, camera, mesh, at, rand } from './_lab.js';

````

**File `src/fx/geometry.js`, part 3 of 15**

<!-- file: src/fx/geometry.js part 3/15 -->
````js

export const ROADS = [
  { name: 'empty', weight: 3, edges: [0, 0, 0, 0] }, { name: 'h', weight: 2, edges: [0, 1, 0, 1] }, { name: 'v', weight: 2, edges: [1, 0, 1, 0] },
  { name: 'cross', edges: [1, 1, 1, 1] }, { name: 'ne', edges: [1, 1, 0, 0] }, { name: 'es', edges: [0, 1, 1, 0] }, { name: 'sw', edges: [0, 0, 1, 1] }, { name: 'wn', edges: [1, 0, 0, 1] },
];

````

**File `src/fx/geometry.js`, part 5 of 15**

<!-- file: src/fx/geometry.js part 5/15 -->
````js

````

**File `src/fx/geometry.js`, part 7 of 15**

<!-- file: src/fx/geometry.js part 7/15 -->
````js

````

**File `src/fx/geometry.js`, part 9 of 15**

<!-- file: src/fx/geometry.js part 9/15 -->
````js

````

**File `src/fx/geometry.js`, part 11 of 15**

<!-- file: src/fx/geometry.js part 11/15 -->
````js

````

**File `src/fx/geometry.js`, part 13 of 15**

<!-- file: src/fx/geometry.js part 13/15 -->
````js

````

**File `src/fx/geometry.js`, part 15 of 15**

<!-- file: src/fx/geometry.js part 15/15 -->
````js

const cam = (p = [0, 4, 8], l = [0, 0.8, 0]) => camera(p, l, 42);
const balls = () => { const R = rand(3); return Array.from({ length: 24 }, (_, i) => ({ p: [(R() - 0.5) * 1.2, 0.6 + i * 0.32, (R() - 0.5) * 1.2], r: 0.24 })); };

export default [
  { id: 'T10', name: 'Wave Function Collapse', demo: (_e, on) => {
    const s = scene(), W = 7, H = 11, R = rand(4);
    const grid = on ? wfc(ROADS, W, H, 8) : Array.from({ length: W * H }, () => ROADS[(R() * ROADS.length) | 0].name);
    const bar = new THREE.BoxGeometry(0.14, 0.06, 0.56), m = new THREE.MeshStandardMaterial({ color: 0xf0e0b0 });
    grid.forEach((name, i) => {
      const x = (i % W - 3) * 0.9, z = (((i / W) | 0) - 6) * 0.9, e = ROADS.find((t) => t.name === name).edges;
      e.forEach((open, k) => { if (!open) return; const b = new THREE.Mesh(bar, m); const a = -k * Math.PI / 2; b.rotation.y = a; b.position.set(x + Math.sin(k * Math.PI / 2) * 0.22, 0.05, z - Math.cos(k * Math.PI / 2) * 0.22); s.add(b); });
    });
    return { scene: s, camera: camera([0, 11, 4], [0, 0, -1], 45) };
  }, check: () => { const g = wfc(ROADS, 6, 6, 2), e = (i) => ROADS.find((t) => t.name === g[i]).edges; let bad = 0; for (let y = 0; y < 6; y++) for (let x = 0; x < 6; x++) { if (x < 5 && e(y * 6 + x)[1] !== e(y * 6 + x + 1)[3]) bad++; if (y < 5 && e(y * 6 + x)[2] !== e((y + 1) * 6 + x)[0]) bad++; } return { ok: bad === 0, value: `${bad} mismatched edges` }; } },
  { id: 'T14', name: 'Boolean Cuts', demo: (_e, on) => {
    const s = scene(); const g = wallWithHoles(3, 3.2, 0.3, on ? [{ x: -0.7, y: 2.1, w: 0.9, h: 1 }, { x: 0.8, y: 2.1, w: 0.9, h: 0.9, round: true }, { x: 0, y: 0.65, w: 0.8, h: 1.3 }] : []);
    const m = mesh(g, 0xc9a37a); m.rotation.y = -0.5; s.add(m, at(mesh(new THREE.SphereGeometry(0.4, 24, 16), 0x3060c0), 0.5, 2.1, -1.2));
    return { scene: s, camera: camera([0, 2.2, 7.5], [0, 1.6, 0], 40) };
  } },
  { id: 'T16', name: 'GPU Instancing', sameImage: true, demo: (_e, on) => {
    const s = scene(), g = new THREE.ConeGeometry(0.12, 0.5, 8), m = new THREE.MeshStandardMaterial({ color: 0x4a8a4a });
    const place = (i, d) => { d.position.set((i % 40 - 19.5) * 0.3, 0.25, -Math.floor(i / 40) * 0.4 + 2); };
    if (on) s.add(instanced(g, m, 1200, place));
    else for (let i = 0; i < 1200; i++) { const o = new THREE.Mesh(g, m); place(i, o); s.add(o); }
    return { scene: s, camera: cam() };
  }, check: ({ off, on }) => ({ ok: on.info.calls < 10 && off.info.calls > 500, value: `draw calls ${off.info.calls} -> ${on.info.calls}` }) },
  { id: 'T22', name: 'High-Poly Models', demo: (env, on) => {
    const s = scene(), n = on ? segmentsFor(1.2, 4.6, 40, env.H) : 10;
    s.add(at(mesh(new THREE.SphereGeometry(1.2, n, Math.ceil(n / 2)), 0xc86a50), 0, 1.3, 0));
    return { scene: s, camera: camera([0, 1.8, 4.6], [0, 1.3, 0], 40) };
  }, check: () => ({ ok: segmentsFor(1, 2, 40, 1920) > segmentsFor(1, 20, 40, 1920), value: `near ${segmentsFor(1, 2, 40, 1920)} / far ${segmentsFor(1, 20, 40, 1920)} segments` }) },
  { id: 'T50', name: 'Frustum Culling', sameImage: true, demo: (_e, on) => {
    const s = scene(), g = new THREE.BoxGeometry(0.4, 0.4, 0.4), m = new THREE.MeshStandardMaterial({ color: 0xb06090 });
    for (let i = 0; i < 400; i++) { const o = new THREE.Mesh(g, m); o.position.set((i % 20 - 10) * 2, 0.2, (Math.floor(i / 20) - 10) * 2); o.frustumCulled = on; s.add(o); }
    return { scene: s, camera: camera([0, 2, 3], [0, 0.5, -3], 40) };
  }, check: ({ off, on }) => ({ ok: on.info.calls < off.info.calls * 0.5, value: `draw calls ${off.info.calls} -> ${on.info.calls}` }) },
  { id: 'T71', name: 'Rigid Body Dynamics', demo: (_e, on) => {
    const s = scene(), list = balls(), at_ = simulateSpheres(list, { duration: 3 }), pose = at_(on ? 2.6 : 0);
    pose.forEach((p, i) => s.add(at(mesh(new THREE.SphereGeometry(0.24, 24, 16), i % 2 ? 0xd08040 : 0x4080c0), p.x, p.y, p.z)));
    return { scene: s, camera: cam([0, 4.5, 9], [0, 2, 0]) };
  }, check: () => { const end = simulateSpheres(balls(), { duration: 3 })(3); let worst = 0; for (let i = 0; i < end.length; i++) for (let j = i + 1; j < end.length; j++) worst = Math.max(worst, 0.48 - end[i].distanceTo(end[j])); return { ok: worst < 0.06 && end.every((p) => p.y >= 0.239), value: `worst overlap ${worst.toFixed(3)} m, none below floor` }; } },
  { id: 'T72', name: 'Collision Mesh', demo: (_e, on) => {
    const s = scene(), a = new THREE.Vector3(0, 0.6, 0), b = new THREE.Vector3(0, 2, 0), R = rand(6);
    s.add(at(mesh(new THREE.CapsuleGeometry(0.6, 1.4, 8, 32), 0x707888, { transparent: true, opacity: 0.55 }), 0, 1.3, 0));
    for (let i = 0; i < 200; i++) { const p = new THREE.Vector3((R() - 0.5) * 1.1, R() * 2.6, (R() - 0.2) * 0.9); if (on) pushOutOfCapsule(p, a, b, 0.66); s.add(at(mesh(new THREE.SphereGeometry(0.05, 8, 6), 0xffb030), p.x, p.y, p.z)); }
    return { scene: s, camera: cam([0, 2, 6], [0, 1.3, 0]) };
  }, check: () => { const p = new THREE.Vector3(0.1, 1, 0), hit = pushOutOfCapsule(p, new THREE.Vector3(0, 0, 0), new THREE.Vector3(0, 2, 0), 0.5); return { ok: hit && Math.abs(Math.hypot(p.x, p.z) - 0.5) < 1e-9, value: 'point pushed to the capsule surface' }; } },
];
````

**File `src/fx/motion.js`, part 1 of 15**

<!-- file: src/fx/motion.js part 1/15 -->
````js
// @ts-check
import { THREE, scene, camera, mesh, at, rand } from './_lab.js';

````

**File `src/fx/motion.js`, part 3 of 15**

<!-- file: src/fx/motion.js part 3/15 -->
````js

````

**File `src/fx/motion.js`, part 5 of 15**

<!-- file: src/fx/motion.js part 5/15 -->
````js

````

**File `src/fx/motion.js`, part 7 of 15**

<!-- file: src/fx/motion.js part 7/15 -->
````js

````

**File `src/fx/motion.js`, part 9 of 15**

<!-- file: src/fx/motion.js part 9/15 -->
````js

````

**File `src/fx/motion.js`, part 11 of 15**

<!-- file: src/fx/motion.js part 11/15 -->
````js

````

**File `src/fx/motion.js`, part 13 of 15**

<!-- file: src/fx/motion.js part 13/15 -->
````js

````

**File `src/fx/motion.js`, part 15 of 15**

<!-- file: src/fx/motion.js part 15/15 -->
````js

const cam = () => camera([0, 2, 7], [0, 1.4, 0], 40);
const seg = (a, b, r, color) => { const d = b.clone().sub(a), m = mesh(new THREE.CapsuleGeometry(r, d.length(), 6, 16), color); m.position.copy(a).addScaledVector(d, 0.5); m.quaternion.setFromUnitVectors(new THREE.Vector3(0, 1, 0), d.normalize()); return m; };

export default [
  { id: 'T12', name: 'Quaternion Rotation', demo: (_e, on) => {
    const s = scene(), q0 = new THREE.Quaternion(), q1 = quatAim(new THREE.Vector3(0, 1, 0), new THREE.Vector3(1, -0.4, 0.4));
    for (let i = 0; i <= 6; i++) { const m = mesh(new THREE.ConeGeometry(0.12, 1.6, 12), new THREE.Color().setHSL(i / 9, 0.7, 0.55).getHex()); m.geometry.translate(0, 0.8, 0); m.position.set(0, 1.4, 0); m.quaternion.copy(on ? orient(q0, q1, i / 6) : q0); s.add(m); }
    return { scene: s, camera: cam() };
  }, check: () => { const a = new THREE.Quaternion(), b = new THREE.Quaternion().setFromAxisAngle(new THREE.Vector3(0, 0, 1), 2); return { ok: Math.abs(orient(a, b, 0.5).angleTo(a) - 1) < 1e-6 && Math.abs(orient(a, b, 0.5).length() - 1) < 1e-9, value: 'half way = half the angle, unit length' }; } },
  { id: 'T33', name: 'Parallax Layers', demo: (_e, on) => {
    const s = new THREE.Scene(); s.background = new THREE.Color(0x8ec5e8);
    const L = [{ z: -12, color: 0x8aa0c0, height: 2.6, seed: 1, width: 40 }, { z: -6, color: 0x5a7890, height: 1.7, seed: 2, width: 28 }, { z: -2, color: 0x3a5a4a, height: 0.9, seed: 3 }, { z: 0, color: 0x1c2c20, height: 0.2, seed: 4, bumps: 7 }];
    s.add(parallaxLayers(L));
    return { scene: s, camera: camera([on ? 2.2 : 0, 1.8, 9], [on ? 2.2 : 0, 1.6, 0], 45) };
  } },
  { id: 'T35', name: 'Inverse Kinematics', demo: (_e, on) => {
    const s = scene(), root = new THREE.Vector3(-0.8, 2.6, 0), goal = new THREE.Vector3(0.7, 1, 0);
    const k = on ? twoBoneIK(root, goal, 1.2, 1.1, new THREE.Vector3(0, -1, 0.6)) : { mid: new THREE.Vector3(-0.8, 1.4, 0), end: new THREE.Vector3(-0.8, 0.3, 0) };
    s.add(seg(root, k.mid, 0.16, 0xc86040), seg(k.mid, k.end, 0.13, 0xd0a070), at(mesh(new THREE.SphereGeometry(0.2, 24, 16), 0x40c060), goal.x, goal.y, goal.z - 0.25));
    return { scene: s, camera: cam() };
  }, check: () => { const r = new THREE.Vector3(), g = new THREE.Vector3(1, -0.5, 0.3), k = twoBoneIK(r, g, 0.8, 0.7, new THREE.Vector3(0, 0, 1)); return { ok: k.end.distanceTo(g) < 1e-3 && Math.abs(k.mid.length() - 0.8) < 1e-6 && Math.abs(k.mid.distanceTo(k.end) - 0.7) < 1e-6, value: 'end on target, bone lengths kept' }; } },
  { id: 'T36', name: 'Squash and Stretch', demo: (_e, on) => {
    const s = scene(); [[-0.7, 0.6], [0.7, 1.6]].forEach(([x, k]) => { const m = mesh(new THREE.SphereGeometry(0.55, 32, 16), 0xe08040); if (on) squash(m, k); m.position.set(x, 0.55 * m.scale.y, 0); s.add(m); });
    return { scene: s, camera: cam() };
  }, check: () => { const o = new THREE.Object3D(); squash(o, 1.7); return { ok: Math.abs(o.scale.x * o.scale.y * o.scale.z - 1) < 1e-9, value: 'volume stays 1' }; } },
  { id: 'T37', name: 'Secondary Motion', demo: (_e, on) => {
    const s = scene(), drive = (t) => (t < 0.5 ? 0 : 1.2), f = springFollow(drive, 2), head = drive(0.7), tail = on ? f(0.7) : head;
    s.add(at(mesh(new THREE.SphereGeometry(0.45, 32, 16), 0xd07050), head, 2, 0));
    const a = new THREE.Vector3(head, 1.6, 0), b = new THREE.Vector3(tail, 0.4, 0); s.add(seg(a, b, 0.09, 0x503020));
    return { scene: s, camera: cam() };
  }, check: () => { const f = springFollow((t) => (t < 0.2 ? 0 : 1), 3); let peak = 0; for (let t = 0; t < 3; t += 0.01) peak = Math.max(peak, f(t)); return { ok: peak > 1.05 && Math.abs(f(3) - 1) < 0.01, value: `overshoot ${peak.toFixed(2)} then settles` }; } },
  { id: 'T38', name: 'Procedural Wind', demo: (_e, on) => {
    const s = scene(), w = windMaterial(0x4a8a40, { amp: on ? 0.35 : 0 }), R = rand(8), g = new THREE.ConeGeometry(0.09, 1, 6, 6); g.translate(0, 0.5, 0);
    for (let i = 0; i < 260; i++) { const b = new THREE.Mesh(g, w.material); b.position.set((R() - 0.5) * 4, 0, (R() - 0.5) * 4); b.scale.setScalar(0.7 + R()); s.add(b); }
    w.update(0.9);
    return { scene: s, camera: cam() };
  } },
  { id: 'T42', name: 'Hit Stop', demo: (_e, on) => {
    const s = scene(), pos = (t) => -1.6 + t * 3; const t = on ? hitStop(1.0, [0.6], 0.3) : 1.0;
    s.add(at(mesh(new THREE.SphereGeometry(0.4, 32, 16), 0xf0b030), pos(t), 1.4, 0), at(mesh(new THREE.BoxGeometry(0.15, 2, 1), 0x606878), 0.65, 1, 0));
    return { scene: s, camera: cam() };
  }, check: () => { const ok = hitStop(0.5, [0.6], 0.1) === 0.5 && Math.abs(hitStop(0.65, [0.6], 0.1) - 0.6) < 1e-9 && Math.abs(hitStop(1.0, [0.6], 0.1) - 0.9) < 1e-9; return { ok, value: 'holds at 0.6 for 0.1 s, then continues' }; } },
];
````
