# wf/loaders

## Overview

Peak file loaders for the libwfcore layer. Each loader reads a pre-existing
peak file from disk and fills the per-channel peak buffers of a `Waveform`
(`WaveformPrivate.peak.buf[]`). Built as the convenience library
`libloaders.la` (`noinst_LTLIBRARIES` in `Makefile.am`), which is linked into
`libwfcore.la` via `libwfcore_la_LIBADD` in [`../Makefile.am`](../Makefile.am).
Headers are installed to `$(includedir)/waveform/loaders`.

A loader has the `PeakLoader` signature `int (*)(Waveform*, const char*)`
declared in [`../waveform.h`](../waveform.h). The active loader is the global
`wf->load_peak`; it defaults to `wf_load_riff_peak` (set in
`wf_get_instance()` in [`../global.c`](../global.c)) and can be replaced with
`waveform_set_peak_loader()`. `waveform_load_peak()` in `../waveform.c`
invokes it.

## Interface

- `wf_load_riff_peak(Waveform*, const char* peak_file)` (`riff.c`, `riff.h`):
  loads a libwaveform-generated RIFF/WAV peak file (16-bit, alternating
  positive and negative peaks) and returns the number of channels in the peak
  file. Uses `ad_open`/`ad_read_peak` from `decoder/ad.h`, or libsndfile
  (`sf_open`/`sf_readf_short`) when built with `USE_SNDFILE`.
- `wf_load_ardour_peak(Waveform*, const char* peak_file)` (`ardour.c`,
  `ardour.h`): loads an Ardour project peak file (32-bit float peaks,
  negative-first) and converts it to `short` peaks in `positive, negative`
  order. Always returns 1.
- Note: both headers declare the return type as `gboolean`, but the
  definitions return `int` to match `PeakLoader`.

## Invariants

- Peak buffers are allocated only through `waveform_peakbuf_malloc()`
  (`../waveform.c`), which also sets `peak.size`, adds to
  `wf->peak_mem_size`, and registers the waveform in `wf->peak_cache`.
- Peak data layout in memory is interleaved pairs per peak frame:
  index `2*i` is the positive peak and `2*i + 1` is the negative peak
  (`WF_PEAK_VALUES_PER_SAMPLE == 2`). Under `ENABLE_CHECKS`, both loaders warn
  when the signs are violated.
- `riff.c`: the number of peak frames read is capped at
  `ceil(wv->n_frames / WF_PEAK_RATIO)`, or `WF_MAX_PEAK_FRAMES` (7 days at
  192 kHz divided by `WF_PEAK_RATIO`) when `n_frames` is unknown. Any read
  shortfall is zero-filled (non-sndfile path). A peak file with zero frames
  sets `wv->renderable = false`.
- `riff.c` calls `waveform_get_n_frames(wv)` before reading so that
  `wv->n_frames` is populated.
- `ardour.c`: the usable length is derived from the source audio
  (`ceil(waveform_get_n_frames(wv) / WF_PEAK_RATIO)`), because Ardour peak
  files are oversized. The target channel is chosen implicitly: channel 1 if
  `peak.buf[WF_LEFT]` is already set, otherwise channel 0.
- When `wf->load_peak == wf_load_ardour_peak`, `waveform_get_peak_filename()`
  in `../peakgen.c` refuses to compute a cache path, so Ardour peak files
  must be supplied explicitly through `waveform_load_peak()`.

## Side Effects

- Disk reads of the peak file (`open`/`read` in `ardour.c`; decoder or
  libsndfile in `riff.c`).
- Heap allocation of peak buffers owned by the `Waveform` (freed in
  `waveform_finalize`). `ardour.c` also uses a temporary float buffer.
- Mutates `wv->priv->peak.buf[]`, `wv->priv->peak.size`, global
  `wf->peak_mem_size`, and `wf->peak_cache`. `riff.c` may set
  `wv->renderable = false`.
- Emits warnings through `pwarn`/`perr` (`debug/debug.h`).

## Verification

- Run: `make check`
