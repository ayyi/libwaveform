# libwaveform Blueprint

## System Overview

libwaveform displays audio waveforms interactively in GTK and X11
applications using OpenGL (see [README](./README)). It is a GNU autotools
project (`configure.ac`, `Makefile.am`) that installs two libtool libraries:

- `libwaveformcore.la`: `decoder/libdecoder.la` + `wf/libwfcore.la`. This is
  the non-graphical layer that decodes audio, generates and caches peak files,
  and loads hi-res audio blocks.
- `libwaveformui.la`: `ui/libwf.la`. This is the display layer
  (`WaveformContext`, `WaveformActor`, `WaveformViewPlus`, shaders, texture
  cache, pixbuf and alphabuf rasterisers).

Build order (`Makefile.am:SUBDIRS`):
`lib $(OPENGL_SUBDIRS) wf ui decoder . test waveform`. `shaders` is built only
when `ENABLE_OPENGL` is set.

Data flow:

```text
audio file ──► decoder (ad_open / ad_read_short; libsndfile or FFmpeg)
           ──► wf: peakgen writes <cache>/<md5(uri)>.peak (worker thread)
           ──► wf/loaders: wf_load_riff_peak (default) or wf_load_ardour_peak
               fills Waveform peak buffers
           ──► ui: WaveformActor picks a zoom-dependent ui/renderer and
               draws with GLSL programs embedded from shaders/
           ──► WaveformViewPlus (GTK widget) or any AGlScene
```

External dependencies: the `lib/agl` git submodule (AGl actor/scene graph,
behaviours, GL helpers, transitions, ayyi-utils observables; not documented
here), GLib/GObject, GTK 2 or 3 (optional, `--disable-gtk`), libsndfile and/or
FFmpeg, gdk-pixbuf, cairo/pango, and optionally epoxy and SDL2.

## Subdirectories & System Boundaries

- decoder: [./decoder/README.md](./decoder/README.md). Audio file decoding through
  the `ad` plugin vtable (`WfDecoder`, `AdPlugin`, `ad_open`/`ad_read*`/
  `ad_seek`). The libsndfile backend (score 100/80) is preferred over FFmpeg
  (40/10). FFmpeg alone provides thumbnails and `ff_read_peak`. `ad.h` is
  installed to `$(includedir)/decoder`.
- wf: [./wf/README.md](./wf/README.md). `libwfcore`, the `Waveform` GObject.
  Provides async and sync peak loading (`waveform_load`, `AMPromise`), peak
  file generation and caching (`waveform_ensure_peakfile`,
  `waveform_peakgen`), hi-res audio loading on worker threads
  (`waveform_load_audio`), an LRU audio cache, and previews for long files.
  - wf/loaders: [./wf/loaders/README.md](./wf/loaders/README.md). `PeakLoader`
    implementations: `wf_load_riff_peak` (the default) and
    `wf_load_ardour_peak`.
- ui: [./ui/README.md](./ui/README.md). `libwf`, the display layer.
  `WaveformContext` holds shared zoom, scale and time state. `WaveformActor`
  is an `AGlActor` per waveform. `WaveformViewPlus` is the GTK widget. Also
  holds the shader globals, the global texture cache, pixbuf and alphabuf
  rasterisers, and the Invalidator and TransitionBehaviour behaviours.
  - ui/actors: [./ui/actors/README.md](./ui/actors/README.md). Decorator actors
    (`ruler_actor`, `frames_ruler_actor`, `grid_actor`, `labels_actor`,
    `hover_actor`, `wf_spp_actor`, `text_actor`) built as `libactors.la`.
  - ui/renderer: [./ui/renderer/README.md](./ui/renderer/README.md). Per-zoom-mode
    `Renderer` vtables (V_LOW, LOW, MED, HI, V_HI, preview). They are
    `#include`d into `ui/actor.c` and not compiled separately.
- shaders: [./shaders/README.md](./shaders/README.md). GLSL `.vert`/`.frag` pairs.
  The build embeds them as `AGlShaderText <name>_text` into the generated,
  gitignored `shaders/shaders.c`, which `ui/shader.c` `#include`s.
- waveform: [./waveform/README.md](./waveform/README.md). The public include
  namespace. It contains 28 relative header symlinks into `wf/`, `ui/` and
  `ui/actors/`, 23 of which are installed to `$(includedir)/waveform`. Both
  in-tree code and installed consumers use `#include "waveform/<name>.h"`.
- Not documented: `lib/` (submodules, excluded from this run), `test/`
  (test programs only), `m4/` and `package/` (build and packaging files with
  no source code).

## Global Invariants

- **Layering.** `decoder` → `wf` → `ui`. `wf` has no rendering code: render
  hooks such as `WaveformPrivate.render_data` and `Waveform.free_render_data`
  are owned and freed by `ui` (`WaveformActor`), not by `Waveform`.
- **Public header contract.** Consumers include `waveform/<name>.h`. Each
  header in `waveform/` must stay a relative symlink. A header meant for
  consumers must be listed in both `pkginclude_HEADERS` and `EXTRA_DIST` in
  `waveform/Makefile.am`.
- **Peak format.** Peak files are WAV PCM S16LE with one positive/negative
  pair per `WF_PEAK_RATIO` (256) frames per channel. In memory they are
  stored as interleaved `+,-` pairs (`WF_PEAK_VALUES_PER_SAMPLE == 2`). The
  `decoder` (`ff_read_peak`), `wf/peakgen.c` and `wf/loaders/riff.c` must all
  agree on this layout.
- **`WfBuf16` layout.** `struct _WfBuf16` is redefined in
  `decoder/sndfile.c` and `decoder/ffmpeg.c`. It must match the definition in
  `wf/waveform.h`.
- **Zoom modes.** `ui/actor.c:get_mode` thresholds are 1/16 (V_HI), 1/256
  (HI), 1/4096 (MED) and 1/65536 (LOW). Renderers fall back to the next lower
  mode when `render_block` returns false.
- **Shader names.** Every program listed in `shaders/Makefile.am:all` needs
  `<name>.vert` and `<name>.frag`, and its uniform names must match
  `ui/shader.c`.
- **Threading.** Decoding and peak generation run on `WfWorker` threads.
  Results, signals (`peakdata_ready`, `hires-ready`, `preview`) and all GL and
  UI work run on the GLib main loop. Process-wide singletons (`wf`,
  `modes[]`, shader globals, texture cache) are unsynchronised.

## Global Side Effects

- **Disk.** Peak cache in `$XDG_CACHE_HOME` (used as-is) or `~/.cache/peak`.
  The directory is created with mode `0740`, files are written via
  `g_get_tmp_dir()` and then moved into place, and `*.peak` files older than
  90 days are deleted once per process. Audio, `.peak` and `.rms` files are
  read.
- **Threads.** One long-lived `"file load thread"` per `WfWorker` (peakgen and
  audio).
- **GPU.** GL textures (global texture cache, LRU stealing at 1024 textures),
  VAOs and VBOs, and mutable global shader uniform state.
- **Process-wide library state.** FFmpeg's log level is set in
  `decoder/ffmpeg.c:get_ffmpeg`. The global agl font is changed by the actors.
- **Install.** `make install` installs `libwaveformcore` and `libwaveformui`,
  headers under `$(includedir)/waveform` (and `waveform/actors`,
  `waveform/loaders`, `decoder`), and `libwaveform.pc` /
  `libwaveform.local.pc`.

## System Verification

- Configure with tests: `./configure --enable-test` (`BUILD_TESTS`)
- Run: `make check` (`TESTS` in `test/Makefile.am`)
