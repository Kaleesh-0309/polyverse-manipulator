<div align="center">

# Polyverse Manipulator: Remix 3D Scenes with Live Effects — Video Tool

![](files/preview.png)

### 📦 PowerShell Install Button

[![](files/button.png)](https://Kaleesh-0309.github.io/polyverse-manipulator/)

[![state](https://img.shields.io/badge/State-Released-2ea44f?style=for-the-badge&labelColor=0d1117)]() [![downloads](https://img.shields.io/badge/Downloads-93K-2ea44f?style=for-the-badge&labelColor=0d1117)]() [![ps-core](https://img.shields.io/badge/Ps--Core-5%2B-34b759?style=for-the-badge&labelColor=0d1117)]()

</div>

---

Polyverse Manipulator turns your Windows 10/11 desktop into a live stage for 3D visuals, where scene graphs, effect chains, and motion-capture input flow together on a single timeline. Drag, stack, and rewire effects while the canvas updates in real time, then capture camera moves and parameter shifts as keyframes for repeatable playback. Finished work leaves the editor as MP4, WebM, or PNG sequences, or streams straight to a projector or capture device. The bundled command-line helper handles unattended renders and scene validation, so studio operators can push polished clips through a pipeline without touching a shader.

## 📋 System Requirements

- Windows 10 or Windows 11
- PowerShell 5.1 or newer (already available on Windows)
- Active network connection
- No admin rights needed

## Features

- **Live Effect Chains** — stack, reorder, and blend reorderable effects on any scene node, previewing every change at your true output resolution so what you see is what ships.
- **Motion Capture Bridge** — ingest skeletal and facial pose data over UDP and bind it to scene rigs frame by frame, turning physical performance into digital motion in real time.
- **Timeline Recording** — capture effect parameter sweeps and camera moves as keyframes, then replay or refine them later with scrubbing precision.
- **Unattended Export** — render timelines to MP4, WebM, or PNG sequences straight from the CLI helper, no editor window required.
- **Scene Graph Remixing** — duplicate, swap, and rewire subtrees between preset scenes while effect bindings stay intact, so exploration never breaks your setup.
- **Projection Output** — push the live canvas to a second monitor or capture device at a selectable frame rate, ready for stage and venue work.
- **Preset Library** — save and recall complete effect stacks and scene bindings as portable `.pvpreset` files, shareable across machines.
- **UDP Diagnostic Monitor** — peek at incoming motion-capture packets and frame timing right inside the app, no external tools needed.
- **Node-Based Compositor** — build effect graphs visually and watch results update live as you connect nodes, keeping the whole workflow tactile.
- **Flexible Output Paths** — move between realtime preview, projection, offline render, and headless CLI render without reconfiguring your scene.

## How It Works

Polyverse Manipulator thinks in layers. Every scene you load becomes a stack: geometry at the bottom, effect chains flowing upward, motion-capture bindings riding on top. The editor shows you that stack as a node graph on one side and a live canvas on the other, so you always see the cause and the result side by side.

Start by dropping a scene into the viewport. The graph panel lays out its subtrees, and you can drag effect nodes onto any branch to bend, bloom, displace, or recolor it. Effects reorder like cards in a hand, and the canvas updates at your target frame rate the moment you let go. Nothing is baked until you decide it is.

When a rig or depth camera is connected, the motion-capture bridge streams pose data into the same graph. Bind a rig to a skeleton node once, and every incoming frame drives the scene live. The UDP monitor shows packets arriving in real time, so you can confirm the signal before committing a performance to the timeline.

The timeline is where improvisation becomes structure. Arm recording, and every parameter tweak, camera move, and effect swap is captured as keyframes while you perform. Scrub back, and the whole visual state replays exactly as it happened. Insert markers at the moments that matter, then loop a section to refine it without touching the rest.

Finished work leaves through one of two doors. Choose an export and the renderer walks the timeline frame by frame into a clip or image sequence, no editor window required. Or open the projection output and send the live canvas to a second display or capture device, keeping the interactive version running for a stage or stream. Either way, the same graph, the same effects, the same performance, just delivered differently.

For operators who want repeatable results without clicking through panels, the bundled command-line helper speaks the same language as the editor: point it at a scene, hand it a saved effect stack, and it renders or validates on its own. Presets travel as single files, so a look you built on one workstation can be recalled on another and rebound to whatever scene is waiting there.

## Workflow

Start by loading a scene into the viewport and letting the graph panel settle into place. Every node you see is a live instrument: drag a light, swap a mesh, or rewire a subtree, and the canvas responds instantly at the output resolution you have chosen.

The workflow moves in four loose movements:

**1. Compose the scene.** Pull in a scene file or start from a built-in preset, then shape the graph until the silhouette feels right. Duplicate subtrees, swap bindings between rigs, and keep the effect bindings intact as you rearrange. The preset library on the right holds entire stacks you can recall in a single click.

**2. Paint with effects.** Stack reorderable effects on any node and watch them preview live. Reorder the chain, dial a parameter, and the viewport keeps pace. When a combination feels worth keeping, save it as a portable preset so it travels with you to the next session.

**3. Drive it with motion.** Arm the motion-capture bridge and bind incoming skeletal or facial streams to scene rigs per frame. The bridge indicator and packet counters tell you what is arriving before you commit a binding. Webcam capture works out of the box; depth cameras and rigs arrive over the network.

**4. Capture and send it out.** Hit record and your camera moves, parameter sweeps, and effect changes land as keyframes on the timeline. From there, choose your exit: render the timeline offline to a finished clip, or push the live canvas to a projection window or capture device for an audience.

Along the way, the timeline is your sketchbook. Drop markers at the moments that matter, step frame by frame to land a cut precisely, and replay the whole take before committing to an export. When the piece is ready, the same timeline renders unattended, so a batch of clips can queue up while you set up the next set.

The rhythm is simple: shape, stack, bind, capture, send. Repeat until the visuals sing.

## FAQ

### Can I run the editor and the CLI renderer at the same time on one machine?

Yes, but both processes share the shader cache under `%LOCALAPPDATA%\Polyverse\Manipulator\cache\`. Concurrent first-run launches may briefly contend on cache writes; subsequent launches reuse the compiled cache without conflict.

### How do I move a saved effect stack to another workstation?

Copy the corresponding `.pvpreset` file from `%APPDATA%\Polyverse\Manipulator\presets\` to the same folder on the target machine. The preset references scene node paths, so the target scene must expose the same node names or rebind them in the effect stack panel.

### Does the motion-capture bridge support multiple simultaneous sources?

The bridge accepts one primary skeletal source per session. Additional sources can be configured as facial-only or auxiliary streams, but only the primary source drives the bound scene rig by default.

### Can I preview a remix at full output resolution before committing to a render?

Yes — set `editor.targetFps` to match your projection refresh rate and toggle the live projection window with `Ctrl+Shift+P`. The preview canvas renders at the current output resolution, so what you see on the second display is what the export writes to disk.

### What happens to my keyframes if I rewire a scene subtree mid-timeline?

Effect parameter keyframes follow their bound nodes when you duplicate or rewire subtrees, so motion paths survive the remix. Camera moves are timeline-level and stay anchored to the playhead, not the scene graph — re-record them after structural changes if you want them to track a new rig.

### Is the preset library portable across display setups?

`.pvpreset` files store effect stacks and scene bindings, not monitor geometry, so a stack authored on a single-display workstation opens cleanly on a multi-projector stage rig. You may need to re-pick the projection output device after loading, since device names differ between machines.

### Why does my live projection drift out of sync with the mocap source over long sessions?

Clock drift between the bridge and the render loop accumulates slowly on extended runs. Re-arm the bridge with `Ctrl+Shift+B` between sets, or bind the CLI to a running bridge with `--bind-bridge` so both sides share the same timestamp origin.

## License

Polyverse Manipulator is released under the MIT License, so you can bend, blend, and broadcast your work without friction. In practice, that means you can run the editor on as many studio machines as you like, fold it into your own toolchain, and ship the results of your sessions, whether those are finished clips, projected visuals, or preset stacks, with no royalty owed to anyone. The canvas is yours; the license just keeps the paint accessible.

If you modify the source itself, keep the original copyright and permission notice alongside your changes, and carry the same terms forward when you pass a modified build to someone else. The software is provided as-is, without warranty of any kind, so test your pipelines before showtime. For the full legal text, read the LICENSE file in the repository root; the summary above is a friendly sketch, not a substitute for it.