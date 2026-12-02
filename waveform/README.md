# waveform (public include namespace)

## Overview

`waveform/` holds no real source. Every `*.h` here is a **relative symbolic
link** into `../wf/` (core library, `libwaveformcore`) or `../ui/` (GL/GTK
display layer, `libwaveformui`). The only regular files are `Makefile.am` and
its generated `Makefile.in` and `Makefile`.

The directory flattens the internal `wf/`, `ui/` and `ui/actors/` layout into
the single `waveform/` include prefix that consumers use. Because
`wf/Makefile.am` and `ui/Makefile.am` pass `-I$(top_srcdir)`, in-tree code and
tests use the same `#include "waveform/<name>.h"` spelling as code built
against an installed copy (`$(includedir)/waveform`). This is the "mirror
uninstalled case" described in commit `6d405c8`.

To change a header, edit the symlink target in `wf/` or `ui/`. Do not edit
or replace the links here.

## Interface

### Header map (symlink -> real file)

| Public name (`waveform/…`) | Target | Installed (`pkginclude_HEADERS`) |
| --- | --- | --- |
| `typedefs.h` | `../wf/typedefs.h` | yes |
| `waveform.h` | `../wf/waveform.h` | yes |
| `peakgen.h` | `../wf/peakgen.h` | yes |
| `promise.h` | `../wf/promise.h` | yes |
| `utils.h` | `../wf/utils.h` | yes |
| `private.h` | `../wf/private.h` | yes |
| `audio.h` | `../wf/audio.h` | no (EXTRA_DIST only) |
| `worker.h` | `../wf/worker.h` | no (EXTRA_DIST only) |
| `ui-typedefs.h` | `../ui/typedefs.h` | yes |
| `ui-utils.h` | `../ui/utils.h` | yes |
| `ui-private.h` | `../ui/private.h` | yes |
| `view_plus.h` | `../ui/view_plus.h` | yes |
| `actor.h` | `../ui/actor.h` | yes |
| `context.h` | `../ui/context.h` | yes |
| `shader.h` | `../ui/shader.h` | yes |
| `fbo.h` | `../ui/fbo.h` | yes |
| `texture_cache.h` | `../ui/texture_cache.h` | yes |
| `debug_helper.h` | `../ui/debug_helper.h` | yes |
| `invalidator.h` | `../ui/invalidator.h` | no (EXTRA_DIST only) |
| `pixbuf.h` | `../ui/pixbuf.h` | no (EXTRA_DIST only) |
| `transition_behaviour.h` | `../ui/transition_behaviour.h` | no (EXTRA_DIST only) |
| `framesruler.h` | `../ui/actors/framesruler.h` | yes |
| `grid.h` | `../ui/actors/grid.h` | yes |
| `hover.h` | `../ui/actors/hover.h` | yes |
| `labels.h` | `../ui/actors/labels.h` | yes |
| `ruler.h` | `../ui/actors/ruler.h` | yes |
| `spp.h` | `../ui/actors/spp.h` | yes |
| `text.h` | `../ui/actors/text.h` | yes |

The `ui/` headers get a `ui-` prefix when their names would clash with a `wf/`
header (`typedefs.h`, `utils.h`, `private.h`).

### Build rules (`Makefile.am`)

- `pkgincludedir=$(includedir)/waveform`. The 23 headers marked "yes" above
  are listed in `pkginclude_HEADERS` and installed there by `make install`.
- `EXTRA_DIST` lists all 28 links, so `make dist` ships the non-installed
  ones too.
- This directory has no compiled targets. The top-level `Makefile.am` builds
  it last: `SUBDIRS = lib $(OPENGL_SUBDIRS) wf ui decoder . test waveform`.
- Installed consumers find the headers through `libwaveform.pc`
  (`Cflags: -I${includedir} …`), as `#include "waveform/<name>.h"`.

### Symbols

This directory defines no symbols of its own. For each header's API, see the
real file in [`../wf/`](../wf/EGM.md) and [`../ui/`](../ui/EGM.md) (core:
`Waveform`, peak generation, promises, utilities; UI: `WaveformActor`,
`WaveformContext`, shaders, FBOs, texture cache, and the
grid/ruler/labels/spp/hover/text/framesruler actors).

## Invariants

- Every `*.h` here must stay a relative symlink (`../wf/…`, `../ui/…`,
  `../ui/actors/…`). Turning one into a copy splits the in-tree and installed
  views of the API.
- The `waveform/<name>` spelling is the public contract. In-tree code relies
  on it: `wf/`, `ui/` and `test/` sources contain
  `#include "waveform/actor.h"`, `"waveform/ui-utils.h"`,
  `"waveform/ruler.h"` and similar. Renaming a link breaks both in-tree builds
  and downstream users.
- When you add a header that consumers should be able to use, add the link
  **and** list it in both `pkginclude_HEADERS` and `EXTRA_DIST`. If it goes
  only into `EXTRA_DIST`, it works in-tree but is missing from installs.
- No installed header includes a non-installed `waveform/` header (`audio.h`,
  `worker.h`, `invalidator.h`, `pixbuf.h`, `transition_behaviour.h`). Keep it
  that way, or installed builds will fail.
- An installed header must not have a broken symlink target. All 28 links
  currently resolve.

## Side Effects

- `make install` copies the 23 `pkginclude_HEADERS` (link targets) into
  `$(includedir)/waveform/`. `make uninstall` removes them. Nothing else
  happens at build time.
- The actor headers are also installed a second time, to
  `$(includedir)/waveform/actors/`, by `ui/actors/Makefile.am`
  (`pkgincludedir=$(includedir)/waveform/actors`). This means `grid.h`,
  `labels.h`, `ruler.h`, `framesruler.h`, `spp.h`, `hover.h` and `text.h`
  each exist at two installed paths.

## Observations (not enforced; for maintainers)

- Some installed headers include files that are not under this namespace and
  depend on libagl:
  - `view_plus.h` does `#include "actors/background.h"`,
  - Several headers include `agl/*.h`, `ayyi-utils/observable.h` or
    `transition/transition.h`.

  So installed builds also need the agl/ayyi include paths.

## Verification

- Run: `make check` (tests are defined via `TESTS` in `test/Makefile.am`;
  many tests include `waveform/*.h` through these links).
- To confirm every link resolves:
  `for f in waveform/*.h; do [ -e "$f" ] || echo "BROKEN $f"; done`
