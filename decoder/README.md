# decoder

## Overview

`decoder` builds the internal libtool convenience library `libdecoder.la`
(`noinst_LTLIBRARIES` in `Makefile.am`). It is the libwaveform audio file decoding
layer, derived from Robin Gareus's `ad` (audio decoder) plugin abstraction. A
`WfDecoder` handle pairs a `WfAudioInfo` record with a backend vtable
(`AdPlugin`). Two backends are compiled in at build time:

- `sndfile.c` (libsndfile). Built when `ENABLE_SNDFILE` is set and `USE_SNDFILE` is defined.
- `ffmpeg.c` (libavformat/libavcodec/libswscale, plus optional libavfilter). Built when `ENABLE_FFMPEG` is set and `USE_FFMPEG` is defined.

`ad.h` is installed as a public header under `$(includedir)/decoder`
(`pkginclude_HEADERS`). Consumers in this repo include `wf/audio.c`,
`wf/waveform.c`, `wf/peakgen.c`, `wf/loaders/riff.c`, and tests.

## Interface

Types (`ad.h`):

- `WfAudioInfo`: `sample_rate`, `channels`, `length` (ms), `frames`, `bit_rate`, `bit_depth`, `meta_data` (a `GPtrArray` of alternating key/value strings).
- `WfDecoder`: `info`, `b` (the `const AdPlugin*` backend), `d` (backend private data).
- `AdPlugin`: vtable with `eval`, `open`, `close`, `info`, `seek`, `read` (interleaved float), `read_short` (planar `WfBuf16`), `read_s32`.
- `AdPicture`: `width`, `height`, `row_stride`, `data` (a thumbnail image).
- Macros: `ad_is_open(D)` (`D.d != NULL`), `AD_FLOAT_TO_SHORT(A)`, plus `G_DEFINE_AUTO_CLEANUP_CLEAR_FUNC(WfDecoder, ad_clear)`, which enables `g_auto(WfDecoder)`.

Low-level API (`ad.h` / `ad.c`):

- `ad_open(WfDecoder*, const char*)`: picks the backend with the highest `eval` score (`choose_backend`), then calls its `open`.
- `ad_close`, `ad_clear`, `ad_seek`, `ad_read`, `ad_read_short`, `ad_read_s32`, `ad_info`: forward to the backend vtable.
- `ad_finfo(const char*, WfAudioInfo*)`: opens the file, copies `info`, then closes it.
- `ad_clear_nfo`, `ad_free_nfo`, `ad_print_nfo`: `ad_print_nfo` has an empty body because its code is inside `#if 0`.
- `ad_thumbnail`, `ad_thumbnail_free`: thumbnails work with the ffmpeg backend only. Size is fixed at 200.
- `ad_read_mono_dbl(WfDecoder*, double*, size_t)`: downmixes to mono doubles for FFTW clients.
- `get_sndfile()` (if `USE_SNDFILE` is defined) and `get_ffmpeg()` (if `USE_FFMPEG` is defined) return the static backend vtables.

Non-header (extern) symbols:

- `ad.c: ad_read_peak`: calls `ff_read_peak` when ffmpeg is enabled. Otherwise it returns -1.
- `ad.c: int16_to_float`
- `ffmpeg.c: ad_info_ffmpeg`, `ad_open_ffmpeg`, `ad_close_ffmpeg`, `ad_read_ffmpeg`, `ff_read_peak`, `get_scaled_thumbnail`
- `sndfile.c: ad_info_sndfile`, `ad_read_short_sndfile`, `ad_eval_sndfile`

Internal header:

- `debug.h`: the `dbg`, `perr`, `gwarn`, `pwarn`, and `PF0` macros. It also declares `extern int wf_debug`.

## Invariants

- Backend selection (`ad.c: choose_backend`): a backend is chosen only if its score is strictly greater than 0.
  - `ad_eval_sndfile` returns 100 for known libsndfile extensions (`.wav`, `.aiff`, `.au`, `.w64`, and others) and 80 for `.flac` and `.ogg`. If the file has no extension or the extension is longer than 5 characters, it test-opens the file and returns 100 or 5.
  - `ad_eval_ffmpeg` returns 40, or 10 when the file has no extension.
  - Result: sndfile wins for formats it supports, and ffmpeg handles everything else.
- When `USE_FFMPEG` is defined, `ad_open` does not null-check the selected backend (`ad.c: ad_open`). The null check and its warning run only in the non-ffmpeg build.
- `ad_open` zeroes `d->info` (`ad_clear_nfo`) before opening. Callers must release `info.meta_data` with `ad_free_nfo` (see the comments on `ad_open`, `ad_info`, and `ad_finfo`).
- Read-length conventions:
  - `ad_read` and `ad_read_s32` take `len` as a sample count (`n_frames * n_channels`) and return a frame count.
  - `ad_read_short` fills at most `WfBuf16.size` frames per channel and returns the number of frames.
  - Planar output covers at most 2 channels (`WF_STEREO`; `MIN(2, ...)` in ffmpeg.c).
- `struct _WfBuf16` is defined again in both `sndfile.c` and `ffmpeg.c` ("also defined in waveform.h"). All definitions must keep the same layout.
- ffmpeg backend (`ad_open_ffmpeg`): the sample format chooses the `read`, `read_planar`, and `read_s32` function pointers.
  - Only `AV_SAMPLE_FMT_FLTP` sets `read_s32`. `ff_read_s32` calls it without a null check.
  - `S32`, `S32P`, and `U8` leave `read` unset. `ad_read_ffmpeg` then returns -1 through `g_return_val_if_fail`.
- `ff_read_peak` requires 2-byte samples (`data_size == 2`). It writes the peakfile layout L+, L-, R+, R-.
- `ad_seek_ffmpeg`:
  - Does nothing if `pos == output_clock`.
  - Otherwise it seeks to `MAX(0, pos - 8192)` and returns that adjusted value. Reads then discard frames before `seek_frame`.
- sndfile backend: `ad_read_sndfile` supports bit depths 16, 24, and 32. `ad_read_short_sndfile` supports 8, 16, 24, and 32. `ad_read_s32_sndfile` supports 8, 16, and 24.
- `ad_info` passes `d->d` (backend private data) to `b->info`, but the `AdPlugin.info` signature expects a `WfDecoder*` (`ad.c: ad_info`).
- `ad_close_ffmpeg` frees the private struct through a local copy (`g_clear_pointer(&f, g_free)`), so `WfDecoder.d` is not reset to NULL. `ad_close_sndfile` does reset it.

## Side Effects

- File I/O:
  - `sf_open` and `sf_read_*` (sndfile backend).
  - `avformat_open_input`, `av_read_frame`, and `av_seek_frame` (ffmpeg backend).
  - `ad_eval_sndfile` may open and close the file to probe it.
- Heap allocation:
  - Backend private data is allocated with `g_new0` and freed on close.
  - Read functions allocate temporary buffers with `g_malloc0`.
  - `ad_read_mono_dbl` keeps a process-wide `static` float buffer and grows it with `realloc`. It is not thread-safe and is never freed.
  - `meta_data` is a `GPtrArray` of lowercased tag keys and values. Tags are reordered as artist, title, album, track, date.
- Global state in `get_ffmpeg`:
  - A one-time static `ffinit` initialization. Older libav versions also call `av_register_all` / `avcodec_register_all`.
  - It calls `av_log_set_level` (`AV_LOG_VERBOSE` when `wf_debug > 1`, otherwise `AV_LOG_QUIET`), which changes the process-wide FFmpeg log level.
- Logging: `dbg` prints to stdout depending on `wf_debug`. `pwarn` and `perr` emit GLib warnings and criticals in the `"Decoder"` log domain (`G_LOG_DOMAIN` in `Makefile.am`).

## Verification

- Run: `make check` (tests are defined by `TESTS` in `test/Makefile.am`; `test/waveform.c` and `test/promise.c` include `decoder/ad.h`)
