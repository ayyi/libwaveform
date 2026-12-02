# shaders

## Overview

GLSL vertex/fragment shader sources for the libwaveform OpenGL renderer. Each
shader program is a `<name>.vert` + `<name>.frag` pair. At build time the pairs
are run through the C preprocessor and embedded as string literals into the
generated file `shaders.c`, which is `#include`d by `ui/shader.c`. Nothing in
this directory is installed; shaders are compiled into the library.

The true sources are the `.vert`/`.frag` files, `Makefile.am`, and
`make_shaders`. `shaders.c` (plus `Makefile` / `Makefile.in`) are generated
build outputs, listed in the top-level `.gitignore`. Do not edit them by hand.

## Interface

### Build entry points

- `Makefile.am:all`: runs `../lib/agl/agl/shaders/make_shaders` (the copy in
  the `agl` submodule, not the local `make_shaders`) with the program list
  `peak peak_nonscaling horizontal vertical hires hires_ng ruler ruler_bottom
  ruler_frames ass cursor`.
- `Makefile.am:clean-local`: deletes `shaders.c`.
- `Makefile.am:SHADERS` / `EXTRA_DIST`: the GLSL files shipped in the dist
  tarball.
- `Makefile.am:Xinstall-data-local`: disabled install rule (the `X` prefix
  keeps it from running). Shaders are no longer installed.
- `make_shaders` (local bash script): regenerates `shaders.c` only if a
  `.vert`/`.frag` is newer than it. For each name `N` it emits
  `AGlShaderText N_text = {"<cpp -P N.vert>", "<cpp -P N.frag>"};`. Its list
  also contains `lines`, which has no source in this directory.

### Generated symbols (in `shaders.c`, type `AGlShaderText`)

`peak_text`, `peak_nonscaling_text`, `horizontal_text`, `vertical_text`,
`hires_text`, `hires_ng_text`, `ruler_text`, `ruler_bottom_text`,
`ruler_frames_text`, `ass_text`, `cursor_text`. They are used in
`ui/shader.c` (for example `peak_shader`, `hires_shader`, `horizontal`,
`vertical`, `ass`, `cursor`, the ruler shaders). `ui/shader.c` also uses
`lines_text`, but only under `#ifdef MULTILINE_SHADER`.

### Shader programs and uniforms

| Program | GLSL dialect | Uniforms (from source) | Notes |
|---|---|---|---|
| `peak` | legacy (`ftransform`, `gl_TexCoord`) | `tex1d`, `tex1d_neg`, `tex1d_3`, `tex1d_4` (sampler1D), `peaks_per_pixel`, `top`, `bottom`, `fg_colour`, `n_channels` | Peak waveform from 1D textures (+ve/-ve per channel) |
| `peak_nonscaling` | legacy | `tex1d`, `tex1d_0neg`, `tex1d_3`, `tex1d_4`, `n_channels` | `top`/`bottom`/`peaks_per_pixel` hard-coded locals; output not colour-tinted |
| `hires` | legacy | same as `peak` | Hi-res peak rendering; hard-coded texture size `1/4096` (TODO in source) |
| `hires_ng` | `#version 330 core` (vert) | `modelview`, `translate` (vert); `tex2d`, `top`, `bottom`, `fg_colour`, `n_channels`, `v_gain`, `tex_height`, `tex_width`, `mm_level` (frag) | Attributes `pos` (loc 0), `texcoord` (loc 1); mipmap-level-aware 2D texture sampling |
| `horizontal` | legacy | `tex2d`, `fg_colour`, `peaks_per_pixel` | Horizontal blur/bloom pass (`blurSize = 1/256`) |
| `vertical` | legacy | `tex2d`, `fg_colour` | Vertical 9-tap blur (`blurSize = 1/256`) |
| `ruler` | legacy + `attribute vertex` | `modelview`, `translate`; `samples_per_pixel`, `beats_per_pixel`, `viewport_left`, `fg_colour`, `markers[10]` | Timeline ruler |
| `ruler_bottom` | same as `ruler` | same as `ruler` | Ruler variant |
| `ruler_frames` | same as `ruler` | `modelview`, `translate`; `samples_per_pixel`, `pixels_per_unit`, `n_subs`, `viewport_left`, `fg_colour`, `markers[10]` | Frame-based ruler |
| `ass` | `#version 330 core` (vert) | `modelview`, `translate`; `tex2d`, `colour1`, `colour2` | Attributes `position` (loc 0), `texcoord` (loc 1); text/subtitle texture rendering |
| `cursor` | legacy + `attribute vertex` | `modelview`, `translate`; `colour`, `width` | Playback cursor |
| `vertical_peak` | legacy | `tex2d`, `fg_colour`, `peaks_per_pixel` | Not built: missing from both `Makefile.am` lists and `make_shaders` |

## Invariants

- Every program in the `make_shaders` argument list in `Makefile.am:all` must
  have both `<name>.vert` and `<name>.frag` here. The generated
  `<name>_text` symbol is what `ui/shader.c` refers to.
- Adding a new program means changing the program list in `Makefile.am:all`,
  the `SHADERS` list, and the matching `AGlShader` definition in
  `ui/shader.c`.
- Sources are embedded as C string literals line by line (the local
  `make_shaders` runs `cpp -P` and appends ` \` to each line). Source text must
  therefore be valid inside a C string: no unescaped `"`, and no lines that
  break the string. The generated `shaders.c` that the build actually produces
  (using the agl copy of the script) starts each program with
  `#version 130\n`, or `#version 330 ...` for the 330 shaders. So that build
  path behaves differently from the local script. Check the generated output
  before relying on either one.
- Uniform names in GLSL must match the names in `ui/shader.c`
  (`AGlUniformInfo` tables and `glGetUniformLocation` calls, for example
  `"colour1"` in `_ass_set_uniforms`).
- Modern-path vertex shaders (`hires_ng`, `ass`, `cursor`, `ruler*`) map pixel
  coordinates to clip space with
  `vec2(1., -1.) * (pos + translate) / modelview - vec2(1., -1.)`. Callers
  must set `modelview` (viewport half-size) and `translate`.
- `shaders.c` is a generated, gitignored artifact. Edit the GLSL sources, not
  this file.

## Side Effects

- Running `make` here writes `shaders/shaders.c`, but only if it is missing or
  older than a source (the timestamp check in `make_shaders`). `make clean`
  deletes it.
- Generation shells out to `cpp` (the C preprocessor must be on `PATH`).
- There are no runtime side effects in this directory. GPU compilation of the
  embedded text happens in the `agl` library when shaders are first used.

## Verification

- Run: `make check`
- Regenerate only: `make -C shaders` (the result should contain the expected
  `*_text` symbols).
