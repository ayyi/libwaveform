# ui (libwf)

## Overview

The display half of libwaveform. It renders `Waveform` objects (from `wf/`)
with OpenGL through the `lib/agl` actor/scene graph. Its sources build the
noinst convenience library `libwf.la` (`Makefile.am`), which the top-level
`Makefile.am` links into the installed `libwaveformui.la`.

Main parts:

- `WaveformContext` holds shared time-scale and audio state for a group of
  actors.
- `WaveformActor` is the `AGlActor` that draws one waveform. It picks a
  zoom-dependent renderer from [`./renderer`](./renderer/EGM.md).
- `WaveformViewPlus` is a ready-made GTK widget.
- Shader globals, a global GL texture cache, software rasterisation to
  pixbufs and alpha buffers, and AGl behaviours (invalidator, transitions,
  debug).
- Decorator actors live in [`./actors`](./actors/EGM.md).

Conditional build (`Makefile.am`):

- Always built: `pixbuf`, `transition_behaviour`, `invalidator`, `utils`,
  `typedefs.h`, `private.h`.
- `ENABLE_OPENGL` adds `context.c`, `context.root.c`, `actor`, `shader`,
  `texture_cache` and links `actors/libactors.la`.
- `ENABLE_GTK` (inside `ENABLE_OPENGL`) adds `view_plus`.
- `ENABLE_DEBUG` adds `debug_helper`.
- `fbo.c` is not listed and not built, even though `fbo.h` is installed.

Headers are published through symlinks in
[`../waveform/`](../waveform/EGM.md) (installed to
`$(includedir)/waveform`). Some are renamed: `private.h` becomes
`ui-private.h`, `typedefs.h` becomes `ui-typedefs.h` and `utils.h` becomes
`ui-utils.h`. Code includes them as `waveform/<name>.h`. External
dependencies: `lib/agl` (AGlActor, AGlScene, behaviours, shaders, FBO,
GlArea), `transition/` (WfAnimatable, frame clock), `ayyi-utils` observables,
`AMPromise`, GLib/GObject, GTK/GDK, gdk-pixbuf, cairo, and SDL2 under
`USE_SDL`.

## Interface

### Subdirectories

- [actors](./actors/EGM.md): decorator `AGlActor`s (`ruler_actor`,
  `frames_ruler_actor`, `grid_actor`, `labels_actor`, `hover_actor`,
  `wf_spp_actor`, `text_actor`) built as `libactors.la`.
- [renderer](./renderer/EGM.md): per-mode `Renderer` vtables (V_LOW, LOW,
  MED, HI, V_HI, preview), `#include`d into `actor.c`, not compiled
  separately.

### Public symbols by file

| File | Symbols |
| --- | --- |
| `context.h` / `context.c` | GObject `WaveformContext` (`TYPE_WAVEFORM_CONTEXT`). Public fields: `show_rms`, `use_1d_textures`, `root`, `sample_rate`, `bpm`, `samples_per_pixel`, `scaled`, `zoom` and `start_time` (`AyyiObservable*`), `rotation`, `v_gain`. Signals: `dimensions_changed`, `zoom_changed`, `ready`. Functions: `wf_context_new (AGlActor* root)`, `wf_context_new_sdl` (USE_SDL), `wf_context_free`, `wf_context_add_new_actor`, `wf_context_get_zoom`/`set_zoom`, `wf_context_set_scale`, `wf_context_set_start`, `wf_context_set_gain`, `wf_context_queue_redraw`, `wf_context_frame_to_x`, `wf_context_x_to_frame`, `wf_context_print_time`. Macros: `WF_CONTEXT_MIN_ZOOM` (0.1), `WF_CONTEXT_MAX_ZOOM` (51200), `WF_CONTEXT_DEFAULT_SPPX`, `USE_CANVAS_SCALING`. |
| `context.root.c` | `init_hook_new (WaveformContext*)`: an `AGlBehaviour` attached to the context root that does GL init and queues a redraw. |
| `actor.h` / `actor.c` | `struct _WaveformActor` (`actor`, `context`, `waveform`, `region`, `z`, `priv`, plus `render_result` under DEBUG), `WaveformActorFn`, `RenderResult` (DEBUG), `wf_actor_get_class`, `wf_actor_set_waveform`, `wf_actor_set_waveform_sync`, `wf_actor_set_region`, `wf_actor_set_rect`, `wf_actor_set_colour`, `wf_actor_set_full`, `wf_actor_fade_out`, `wf_actor_fade_in`, `wf_actor_set_vzoom`, `wf_actor_scroll_to`, `wf_actor_get_z`, `wf_actor_set_z`, `wf_actor_frame_to_x`, `wf_actor_clear`, `WF_ACTOR_PX_PER_FRAME`, `struct _WfViewPort`, `g_autoptr(WaveformActor)` support. Exported global `modes[N_MODES]`. |
| `view_plus.h` / `view_plus.c` | GTK widget `WaveformViewPlus` (subclass of agl `GlArea`). Functions: `waveform_view_plus_new`, `_load_file`, `_set_waveform`, `_get_zoom`/`_set_zoom`, `_set_start`, `_set_region`, `_set_colour`, `_set_show_rms`, `_add_layer`/`_get_layer`/`_remove_layer`, `_get_context`, `_get_actor`. Keys while focused: `=` zoom in, `-` zoom out, `0`/`9` vertical gain, KP_Home go to start. |
| `shader.h` / `shader.c` | Shader structs `PeakShader`, `HiResShader`, `BloomShader`, `RulerShader`, `RulerFramesShader`, `AssShader`, `CursorShader`, `LinesShader` (MULTILINE_SHADER) and the `NG_U_*` uniform enum. Global instances: `ng_shader`, `ass`, `ruler`, `frames_ruler`, `cursor`. GLSL text comes from `#include "shaders/shaders.c"`. |
| `texture_cache.h` / `texture_cache.c` | Global GL texture pool (only with `WF_USE_TEXTURE_CACHE` and `__wf_private__`). Functions: `texture_cache_ref`/`unref`, `texture_cache_set_on_steal`, `texture_cache_lookup`, `texture_cache_assign_new`, `texture_cache_freshen`, `texture_cache_remove`, `texture_cache_remove_waveform`. Masks: `WF_TEXTURE_CACHE_{LORES,HIRES,HIRES_NG,V_LORES}_MASK`. |
| `pixbuf.h` / `pixbuf.c` | Software rasterisers. The pixbuf functions (`waveform_peak_to_pixbuf`, `_async`, `_full`, `waveform_rms_to_pixbuf`) are compiled only under `USE_GDK_PIXBUF`. `AlphaBuf` functions: `wf_alphabuf_new`, `wf_alphabuf_new_hi`, `wf_alphabuf_free`, `wf_alphabuf_to_pixbuf`, `waveform_peak_to_alphabuf`, `waveform_peak_to_alphabuf_hi`, `waveform_rms_to_alphabuf`. |
| `invalidator.h` / `invalidator.c` | `Invalidator` `AGlBehaviour` holding a validity bitfield and `resolve[]` callbacks. Functions: `invalidator_get_class`, `invalidator_invalidate_item`, `invalidator_queue_check`. |
| `transition_behaviour.h` / `.c` | `TransitionBehaviour` (an array of `WfAnimatable`s), `TransitionValue{,f,64}`, `transition_behaviour_get_class`, `transition_behaviour_set`, `_set_f`, `_set_i64`. |
| `utils.h` / `utils.c` | `wf_int2db`, `wf_deinterleave`/`16` (`__wf_private__`), GTK colour helpers (`USE_GTK`), `wf_colour_rgba_to_float`, `wf_colour_is_dark_rgba`, `wf_load_texture_from_alphabuf`, `wf_get_time`. |
| `typedefs.h`, `private.h` | Forward typedefs for the UI types. `private.h` defines `struct _wf_texture_list` and declares `wf_actor_new` and `wf_actor_print_mode` (DEBUG). |
| `debug_helper.h` / `.c` | `debug_helper_class`, `debug_helper`: a debug behaviour that logs `render_result` changes (ENABLE_DEBUG). |

## Invariants

- **Context first.** `wf_actor_new` requires a `WaveformContext`
  (`g_return_val_if_fail(wfc)`). Create actors with
  `wf_context_add_new_actor`, which takes a context ref that
  `wf_actor_free` releases. Context functions (`set_zoom`, `set_scale`,
  `queue_redraw`) dereference `wfc->root->root` without checks, so the
  context root must be in an `AGlScene`.
- **Waveform before region.** `wf_actor_set_region` requires `a->waveform`
  and rejects `len == 0`, `start > n_frames` and `start+len > n_frames`.
  `wf_actor_set_full` requires the actor to be in a scene (`actor->root`).
  `_wf_actor_allocate_hi` requires a parent.
- **Mode selection** (`actor.c:get_mode`): zoom = width / region.len, or the
  context zoom when `wfc->scaled`. Thresholds are 1/16 (V_HI), 1/256 (HI),
  1/4096 (MED) and 1/65536 (LOW). `wf_actor_paint` returns `true` for
  permanent failures (no waveform, offline, not renderable) and `false` for
  temporary ones, so that parents do not cache the result.
- **Shared render data.** `waveform->priv->render_data[mode]` is shared by
  every actor that displays the same waveform. It must be freed by a
  `WaveformActor` (`waveform_free_render_data`), not by the `Waveform`.
- **Clamping.** `wf_context_set_zoom` clamps to [0.1, 51200] and sets
  `scaled`. `wf_context_set_scale` clamps samples-per-pixel to [1, 1e6].
  `wf_context_set_gain` clamps to [1, 100]. `waveform_view_plus_set_zoom`
  clamps to [1, `WF_CONTEXT_MAX_ZOOM`].
- **Globals are singletons.** `modes[]`, the shader instances, the texture
  cache (`c1`/`c2`) and the `view_plus` key handler table are process-wide,
  shared by all contexts and views, and unsynchronised. All work runs on the
  GLib main loop.
- **GL context.** Shader setters, texture cache allocation and release
  (including the final `texture_cache_unref`), and
  `wf_load_texture_from_alphabuf` need a current GL context.
  `shader.h` declarations are guarded by `#ifdef __gl_h_`.
- `texture_cache_*` calls require a prior `texture_cache_ref` (taken by
  every `WaveformContext` instance). Each cache is capped at 1024 textures,
  allocated in blocks of 20. When full, the LRU texture is stolen through
  `on_steal`.
- `Invalidator`: `item` must be less than `n_types` and less than 32. Resolvers
  run in index order and stop at the first one that returns false.
- `transition_behaviour_set_f` passes a single value, so it is only safe when
  the behaviour has `size == 1`.
- `wf_context_print_time` returns a static buffer and is not reentrant.

## Side Effects

- **Signals.** Each actor connects to the context's `dimensions-changed` and
  `zoom-changed` signals and to the waveform's `hires-ready` and `preview`
  signals, and holds a weak ref on the waveform. The context emits
  `zoom-changed` on animated zoom or scale changes. `WaveformViewPlus`
  connects `peakdata-ready` (never disconnected) and connects or disconnects
  key handlers on focus in and out.
- **Async loading.** `wf_actor_set_waveform` and `wf_actor_init` call
  `waveform_load`. `hi_request_block` calls `waveform_load_audio`.
  `waveform_peak_to_pixbuf_async` and the hires pixbuf paths load audio,
  and the RMS paths call `waveform_load_rms_file`.
  `wf_actor_set_waveform_sync` blocks in `waveform_load_sync`.
- **Main-loop sources.** These are scheduled through idle and timeout
  sources: the invalidator recheck (high-priority idle), the texture cache
  clean (idle), the NG section GC (low-priority idle), redraws through the
  frame clock (`wf_context_queue_redraw`), `WaveformViewPlus` key repeat
  (100 ms), and the `debug_helper` 2 s check.
- **GL resources.** Textures are allocated through the texture cache. The
  renderers upload sections, VAOs and VBOs, and the shader globals hold
  mutable uniform state.
- **Context-wide changes from an actor.** `wf_actor_init` sets
  `context->use_1d_textures = true`, `wf_actor_set_vzoom` changes the
  context gain for every actor, and `wf_actor_set_full` temporarily
  overwrites the global `wf_transition.length`.
- **Stdout.** Debug printing occurs in `texture_cache_print`,
  `debug_helper`, and `pixbuf.c` (`printf("^")`).

### Known code issues (as of this snapshot)

- `context.c:wf_context_queue_redraw`: the non-`USE_FRAME_CLOCK` path reads
  `priv->_last_redraw_time`, which is declared only under `USE_FRAME_CLOCK`.
  That path is not currently compiled because `configure.ac` always defines
  `USE_FRAME_CLOCK`.
- `utils.c:wf_load_texture_from_alphabuf`: the `USE_MIPMAPPING` block
  redeclares `width`.
- `actor.c`: some normally compiled-out code paths still reference a
  `WfActorPriv.animatable` field that no longer exists. Examples are the
  `WF_DEBUG` block in `wf_actor_paint` and `set_region_on_frame_preview`
  when `USE_CANVAS_SCALING` is undefined.

## Verification

- Run: `make check` (tests defined via `TESTS` in `test/Makefile.am`, for
  example `actor`, `view_plus`, `cache`, `multi_scene`, `frame_rate`)
