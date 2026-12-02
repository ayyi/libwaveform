# ui/renderer

## Overview

The per-zoom-mode `Renderer` implementations used by `WaveformActor`. These
`.c` files are **not compiled on their own**. They appear only in
`EXTRA_DIST` of `../Makefile.am` and are `#include`d into `../actor.c` (lines
266-272) in this order: `ng.c`, `res_med.c`, `res_lo.c`, `res_hi.c`,
`res_v_hi.c`, `res_v_low.c`, `preview.c`. They therefore share `actor.c`'s
translation unit and static scope, and they depend on types, globals and
prototypes that `actor.c` declares before the includes (`Renderer`,
`VHiRenderer`, `modes[]`, `TextureRange`, `HI_MIN_TIERS`, the
`wf_actor_get_quad_dimensions` prototype).

- `ng.c` is the shared "NG" engine. It packs 8-bit peak data for up to 32
  blocks (`MAX_BLOCKS_PER_TEXTURE`) into one `GL_TEXTURE_2D` `Section` with 4
  LOD rows (`N_LOD`), and draws it with the shared `ng_shader` (defined in
  `../shader.c`).
- `res_med.c`, `res_lo.c`, `res_hi.c` and `res_v_low.c` define `NGRenderer`
  instances that reuse the `ng_*` callbacks.
- `res_v_hi.c` is a separate `VHiRenderer` that draws raw 16-bit audio as
  anti-aliased line quads through a VBO and `agl.aaline`.
- `preview.c` is a standalone `NGRenderer` used before peaks are loaded.

## Interface

The vtable every file fills (defined in `../actor.c:struct _Renderer`):
`{ Mode mode; new; load_block; pre_render; render_block; post_render; free;
[USE_TEST] is_not_blank, unref, ref_count; AGlShader* shader; int
texture_size }`.

| File | Symbols | Role |
| --- | --- | --- |
| `ng.c` | `Section`, `NGRenderer` (embeds `Renderer` as first member), `HiResNGWaveform`, `ng_load_block`, `ng_pre_render`, `ng_render_block`, `ng_post_render`, `ng_free_waveform`, `ng_finalize_notify`, `ng_make_lod_levels`, `other_lods`, `ng_free_section`, `ng_queue_clean` | Shared engine. `ng_load_block` lazily allocates `render_data[mode]`, fills section buffers per mode, and uploads changed sections. `ng_pre_render` sets the `NG_U_*` uniforms and picks the LOD level. `ng_render_block` maps block `b` to section `b/32` and draws a textured quad. |
| `res_med.c` | `med_renderer`, `med_renderer_new`, `med_renderer_init`, `med_lo_on_steal` | `MODE_MED` renderer. `med_lo_on_steal` is called from the texture-cache steal hook in `../context.c:on_steal`. |
| `res_lo.c` | `lo_renderer`, `lo_renderer_init`, `low_new` | `MODE_LOW` renderer. |
| `res_hi.c` | `hi_renderer`, `hi_renderer_new`, `hi_init`, `hi_request_block`, `hi_gl2_on_steal`, `hi_gl2_cache_print`, `make_texture_data_hi`, `wf_actor_get_quad_dimensions` | `MODE_HI` renderer (`texture_size = WF_PEAK_TEXTURE_SIZE*16`). `hi_request_block` asynchronously loads audio and then calls `load_block`. Also defines `wf_actor_get_quad_dimensions`, which `ng.c`, `preview.c` and `actor.c` use. |
| `res_v_hi.c` | `v_hi_renderer`, `v_hi_renderer_new`, `v_hi_load_block`, `v_hi_pre_render0`/`v_hi_pre_render`, `draw_wave_buffer_v_hi`, `v_hi_free_waveform`, `v_hi_unref` (USE_TEST) | `MODE_V_HI` renderer drawing raw audio lines. Has no `post_render`. |
| `res_v_low.c` | `v_lo_renderer`, `v_lo_renderer_init`, `v_lo_new`, `v_lo_buf_to_tex` | `MODE_V_LOW` renderer. The only renderer that sets `NGRenderer.buf_to_tex`. |
| `preview.c` | `preview_renderer`, `preview_make_data`, `preview_renderer_init`, `preview_renderer_update` | Not in `modes[]`. `actor.c` calls its `pre_render`/`render_block` directly when `num_peaks == 0` and a preview exists, and calls `preview_renderer_update` on preview updates. |

How `actor.c` uses them: `wf_actor_class_init` installs the renderers into
`modes[].renderer`. `get_mode` picks a mode from the zoom. `wf_actor_paint`
calls `pre_render` on each mode change and then `render_block` for each
block. If `render_block` returns false, paint falls back to mode `m-1`,
calling `->new` if that mode has no render data, and calls `post_render` once
at the end.

## Invariants

- Include order is load-bearing. `ng.c` must come first because it defines
  `NGRenderer`, `Section`, `HiResNGWaveform`, `other_lods` and macros such as
  `get_block_size`, which `res_v_low.c` uses. `res_lo.c:lo_renderer_init`
  references `med_renderer`, so `res_med.c` must come before it.
- Zoom thresholds (`../actor.c:get_mode`): zoom > 1/16 is `MODE_V_HI`,
  > 1/256 is `MODE_HI`, > 1/4096 is `MODE_MED`, > 1/65536 is `MODE_LOW`,
  otherwise `MODE_V_LOW`. `modes[]` resolutions: V_LO 16384, LOW 1024,
  MED 256, HI 16, V_HI 1.
- Each `*_renderer_new` / `*_init` may run only once
  (`g_return_val_if_fail(!...ng_data)`).
  `preview_renderer__init` requires an unset shader.
- `res_lo.c:lo_renderer_init` checks `!med_renderer.ng_data` rather than its
  own `lo_renderer.ng_data`. It only passes because `actor.c` calls
  `lo_renderer_init` before `med_renderer_new`. This looks like a copy-paste
  bug, and swapping the call order would break initialisation.
- `ng_pre_render` returns false (which triggers the fallback) when
  `mode >= MODE_V_HI`, or when render data or the shader is missing.
  `ng_render_block` returns false when render data is missing.
  `draw_wave_buffer_v_hi` returns false when audio is missing or offline, so
  paint falls back to HI.
- `MODE_LOW` block indices are standard blocks divided by
  `WF_PEAK_STD_TO_LO` (`../actor.c`).
- `hi_audio_to_texture` (in `ng.c`) requires audio to be loaded
  (`g_return_if_fail(audio.buf16)` and `buf16[b]`).
- `res_med.c:med_lo_on_steal` treats `render_data[mode]` as the legacy
  `WfGlBlock*` layout, not `HiResNGWaveform`.
- GL requirements: `ng_shader` with the `NG_U_*` uniforms
  (`../shader.h`), GL3 VAO/VBO for `res_v_hi.c`, and fixed-function
  `glMultiTexCoord2f` for the legacy `res_med.c:_draw_block_from_1d`.

## Side Effects

- Render data is allocated per waveform in `w->priv->render_data[mode]`
  (`g_malloc0` of `HiResNGWaveform` and section buffers). A
  `g_object_weak_ref` on the `Waveform` frees it, and it is registered in
  `NGRenderer.ng_data`.
- Texture ids come from the global texture cache
  (`texture_cache_assign_new`, with `WF_TEXTURE_CACHE_HIRES_NG_MASK` for HI).
  Sections are fully re-uploaded with `glTexImage2D` on every changed block.
  The `on_steal` hooks clear section or texture state when the cache evicts a
  texture.
- `ng_queue_clean` schedules a `G_PRIORITY_LOW` idle that evicts the oldest
  sections. It uses file-static `idle_id`/`oldest` shared by all renderers.
- `*_init` / `->new` hooks compile `ng_shader` on demand
  (`agl_create_program`). `ng_pre_render` mutates the global `ng_shader`
  uniforms.
- `res_hi.c:hi_request_block` calls `waveform_load_audio` asynchronously and
  then `wf_context_queue_redraw`.
- `res_v_hi.c:v_hi_renderer_new` generates the static `vao`/`vhivbo` on
  every call without deleting earlier ones. `v_hi_pre_render0` permanently
  replaces `pre_render` in the static vtable. `draw_wave_buffer_v_hi` uploads
  with `glBufferData` for each channel and each draw.
- `preview.c:preview_renderer_update` re-uploads LOD levels 0 and 1 only
  (`glTexSubImage2D`). LOD levels 2-3 are recomputed in the CPU buffer but
  not re-uploaded.

## Verification

- Run: `make check` (tests defined via `TESTS` in `test/Makefile.am`;
  for example `res_vhi`, `res_vhi_blocks`, `hires`, `preview`)
