# blender — a tentacle skill

Lets a [tentacle](https://tentacle.so) agent build 3D scenes and renders with **your own Blender 5.x**, headless: it writes a `bpy` script, runs it with `blender -b`, looks at the render, fixes what is wrong, and shows you the final PNG in the session (on the terminal, the phone and the web).


<p align="center">
  <img src="media/v8-render.jpg" alt="A V8 engine block with red valve covers, rendered by Blender from a script the agent wrote" width="49%">
  <img src="media/v8-animation.gif" alt="The same V8 animated: crankshaft turning, pistons and rods moving" width="49%">
</p>
<p align="center"><sub>Both made by a local model (Qwen4 35B-A3B) through tentacle with this skill, from one Italian prompt each: «fammi in Blender un motore V8 e mostrami il render» and «anima il V8: l'albero motore gira e i pistoni salgono e scendono». No hand edits. <a href="media/v8-animation.mp4">MP4 of the animation</a>.</sub></p>

```sh
tentacle package install https://github.com/tentacle-so/blender
```

Then ask, for example: *«make me a coffee cup on a saucer in Blender and show me the render»*. Animations work too (rendered to video).

## Requirements

- Blender 5.x installed on the computer that runs the session (macOS: `/Applications/Blender.app`; Linux: `blender` on the PATH; Windows: the default `C:\Program Files\Blender Foundation\...` install). The skill never downloads or installs Blender.
- Any model that can call tools. Notes for Blender 5 API changes are in `skills/blender/notes-5x.md`.

## What it can do — and the trust you give it

A `bpy` script is Python with full access to your user account. Every command the agent runs still goes through tentacle's normal approval prompt; installing the package does not auto-approve anything.

## Files

- `tentacle-package.json` — the package manifest
- `skills/blender/SKILL.md` — the instructions the agent loads on demand
- `skills/blender/run.py` — the small headless runner
- `skills/blender/notes-5x.md` — Blender 5.x API notes

Licensed under the Apache License 2.0.
