# ui/actors

## Overview

Seven small `AGlActor` subclasses that decorate a `WaveformActor` (rulers,
grid, time labels, playback cursor, hover readout, title/text overlay). They
are built into the noinst convenience library `libactors.la` only when
`ENABLE_OPENGL` is set (`Makefile.am`), which `ui/libwf.la` links via
`OPENGL_LIBADD`. Headers are installed to `$(includedir)/waveform/actors` and
are also exposed in-tree (and installed) through the symlinks in
[`../../waveform/`](../../waveform/EGM.md) (for example `waveform/grid.h`).

Most actors draw through shader globals defined in `../shader.c` (`ruler`,
`frames_ruler`, `cursor`, `ass`) or `agl.shaders.dotted`, and through agl
helpers (`agl_quad`, `agl_rect`, `agl_print`, `agl_textured_rect`).
Dependencies: the `lib/agl` submodule (AGlActor, cache/follow/scrollable_h
behaviours, AyyiObservable, agl text/pango, AGlEvent), GLib, cairo, pango and
GTK when `USE_GTK` is defined.

## Interface

| Header | Symbol | Role |
| --- | --- | --- |
| `ruler.h` | `AGlActor* ruler_actor (WaveformActor*)` | Bars/beats ruler. Uses `RulerShader ruler`; uniforms derived from context `bpm`, `samples_per_pixel`, zoom. Name `"ruler"`, cache behaviour. |
| `framesruler.h` | `AGlActor* frames_ruler_actor (WaveformActor*)` | Frames/time ruler. Uses `RulerFramesShader frames_ruler`; computes `pixels_per_unit` (powers of 10) and `n_subs`. Also named `"ruler"`. |
| `grid.h` | `AGlActor* grid_actor (WaveformActor*)` | Vertical time grid with `mm:ss.s` labels, drawn with `agl.shaders.dotted` and a shared VAO/VBO. Follows `wf_actor` scrolling when it has a `scrollable_h` behaviour. |
| `labels.h` | `AGlActor* labels_actor (WaveformContext*)` | Time labels. `paint` body only compiled under `USE_CANVAS_SCALING`; otherwise it draws nothing. |
| `hover.h` | `AGlActor* hover_actor (WaveformActor*)` | 56x22 box at the parent's top right showing dB level (`wf_int2db`) and time (`wf_context_print_time`) under the pointer. Embeds an `EventSpy` behaviour attached to `wf_actor`. |
| `spp.h` | `SppActor`, `WF_SPP_TIME_NONE`, `AGlActor* wf_spp_actor (WaveformActor*)`, `void wf_spp_actor_set_time (SppActor*, uint32_t ms)` | Song-position-pointer cursor with `MM:SS:mmm` label. Uses `CursorShader cursor`; follows `wf_actor`. Under `USE_GTK` a middle click on the widget sets the time. |
| `text.h` | `Title`, `TextActor`, `text_actor_get_class ()`, `AGlActor* text_actor (WaveformActor*)`, `text_actor_set_colour (TextActor*, uint32_t, uint32_t)`, `text_actor_set_text (TextActor*, char* title, char* text)` | Title (cairo-outlined text rendered to a texture, drawn with `AssShader ass`) and plain text along the bottom of the parent. |

## Invariants

- Constructors `ruler_actor`, `frames_ruler_actor`, `grid_actor`,
  `hover_actor`, `wf_spp_actor` require a non-NULL `WaveformActor*`
  (`g_return_val_if_fail`); `labels_actor` requires a non-NULL context.
  `text_actor` ignores its argument.
- A parent actor is required: every `set_size` handler and
  `spp_actor__init` dereference `actor->parent` without a check.
- Under `USE_GTK`, `spp_actor__init` and `text_actor_init` dereference
  `actor->root->gl.gdk.widget`, so the root must be a GDK-backed `AGlScene`.
- `hover_actor_paint` needs a loaded waveform with `n_channels > 0`.
  `hover.c:event_spy_event` needs `wf_actor` to be in a scene.
- `ruler_set_state` / `frames_ruler_set_state` divide by `context->bpm` and
  the context zoom; both must be non-zero.
- `grid_actor_paint` (and `labels_actor_paint`) return false when
  `context->sample_rate == 0`.
- `SppActor.time` is in milliseconds; `WF_SPP_TIME_NONE` (`UINT32_MAX`)
  hides the cursor and is the initial value.
- `text_actor_set_text` takes ownership of both strings (old values are
  `g_free`d); a NULL `title` leaves the title unchanged.
- `grid.h`, `ruler.h`, `framesruler.h`, `labels.h` do not include the headers
  declaring `AGlActor`, `WaveformActor` or `WaveformContext`; include those
  first.

## Side Effects

- Shared GL state: `grid.c` lazily creates file-static `vao`/`vbo`;
  `ruler`, `frames_ruler`, `cursor`, `ass` and `agl.shaders.dotted` uniforms
  are global, so setting colours on one actor (for example
  `text_actor_set_colour`) affects all instances.
- Global font: `grid`, `labels`, `spp` set temporary fonts and reset to
  `"Roboto 10"`; `hover_actor_paint` sets `"Sans 7.5"` and does not restore
  it.
- `hover` intercepts `wf_actor` events (`AGL_MOTION_NOTIFY`,
  `AGL_LEAVE_NOTIFY`) and invalidates the root on each one; it always returns
  `AGL_NOT_HANDLED`.
- `wf_spp_actor_set_time` (re)starts a 100 ms timeout; `spp` connects a
  `"button-release-event"` handler under `USE_GTK`.
- `grid_actor` subscribes to the scroll observable of the `scrollable_h`
  behaviour.
- `text.c` uploads a `GL_LUMINANCE8_ALPHA8` texture, uses cairo image
  surfaces and Pango layouts, and keeps a file-static `instance_count` and
  `GRegex`.

### Known code issues (as of this snapshot)

- `spp` has no free handler: its timeout and GTK signal handler are never
  removed.

## Verification

- Run: `make check` (tests defined via `TESTS` in `test/Makefile.am`)
