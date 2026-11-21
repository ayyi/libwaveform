# wf (libwfcore)

## Overview

Core non-graphical layer of libwaveform, built as the convenience library
`libwfcore.la` (`noinst_LTLIBRARIES` in `Makefile.am`, linking
`loaders/libloaders.la`). It defines the `Waveform` GObject, which represents
one audio file (mono, stereo, or split stereo `%L`/`%R` file pair), and handles:

- Peak file generation and caching (`peakgen.c`).
- Loading low-resolution peak data into memory (`waveform.c` with
  [`./loaders/`](./loaders/EGM.md)).
- Loading hi-res audio blocks and deriving hi-res peak buffers on a background
  worker thread (`audio.c`, `worker.c`).
- A quick 1024-point preview for long files (`preview.c`, which `waveform.c`
  includes with `#include "preview.c"`; it is listed in `EXTRA_DIST` and not
  compiled separately).
- A minimal promise type (`promise.c`).

Rendering (textures, actors, OpenGL) is not in this directory. Fields such as
`WaveformPrivate.render_data` and `Waveform.free_render_data` are hooks owned
by higher layers. Audio decoding comes from `decoder/ad.h` (`ad_open`,
`ad_read_short`, `ad_seek`), with FFmpeg or libsndfile behind it
(`USE_FFMPEG`/`USE_SNDFILE`).

Public headers are consumed as `waveform/*.h`. `private.h` and the
`__wf_private__` sections are internal.

## Interface

### Types and constants (`typedefs.h`, `waveform.h`, `private.h`)

- `Waveform` (GObject, `TYPE_WAVEFORM`, `WAVEFORM()`, `IS_WAVEFORM()`), with
  public fields `filename`, `n_frames`, `n_channels`, `is_split`,
  `samplerate`, `offline`, `renderable`, `free_render_data`, and `priv`.
- `WF` (the global singleton `wf`, `struct _wf`): `peak_cache`, `load_peak`,
  `audio.cache`, `audio.mem_size`, `audio.access_counter`, and `audio_worker`.
- `WfBuf16`, `RmsBuf`, `Peakbuf`, `WfPeakBuf`, `WfAudioData`, `WfPreview`,
  `WfSampleRegion`, `WfRectangle`, `WfFrRange`, `PeakLoader`, and the
  callback types `WfCallback`, `WfCallback2`, `WfCallback3`, `WfCallback4`,
  `WfAudioCallback`, `WfPeakfileCallback`.
- Enums: `WF_MONO`, `WF_STEREO`, `WF_LEFT`, `WF_RIGHT`, `WF_MAX_CH`.
  Private: `Mode` (`MODE_V_LOW` .. `MODE_V_HI`) and `WaveformState`
  (`WAVEFORM_LOADING`, `WAVEFORM_CHECKS_DONE`).
- Constants: `WF_PEAK_RATIO` (256), `WF_PEAK_TEXTURE_SIZE` (256),
  `WF_PEAK_VALUES_PER_SAMPLE` (2), `MAX_TIERS` (8, `audio.h`), and the private
  `WF_PEAK_BLOCK_SIZE` (64k frames), `TEX_BORDER` (2),
  `WF_SAMPLES_PER_TEXTURE`, and `PREVIEW_SIZE` (1024).
- Signals on `Waveform`: `peakdata_ready` (no args), `hires-ready`
  (`int block_num`), and `preview` (`WfPreview*`).

### Waveform API (`waveform.h`, `waveform.c`)

- Construction: `waveform_get_type`, `waveform_new`, `waveform_construct`,
  `waveform_load_new_sync`, `waveform_set_file`.
- Peak loading: `waveform_load` (async, `WfCallback3`), `waveform_load_sync`,
  `waveform_load_peak(w, peak_file, ch_num)`, `waveform_peak_is_loaded`,
  `waveform_set_peak_loader`.
- Info: `waveform_get_n_frames`, `waveform_get_n_channels` (never returns more
  than 2), `waveform_find_max_audio_level`, `wf_get_peakbuf_len_frames`.
- RMS: `waveform_load_rms_file` (reads `<filename>.rms`).
- Hi-res audio (`audio.c`): `waveform_load_audio` (async, queued on
  `wf->audio_worker`), `waveform_load_audio_sync`.
- Private (`private.h`): `wf_get_instance`, `wf_peakbuf_get_max_size`,
  `waveform_peakbuf_malloc`, `waveform_get_peakbuf_n`,
  `waveform_peakbuf_assign`, `waveform_peakbuf_regen`,
  `waveform_peakbuf_free`, `waveform_get_n_audio_blocks`,
  `waveform_audio_free`, `waveform_get_rhs`, `waveform_texture_hi_new`,
  `waveform_texture_hi_free`, `preview_unref`, `preview_set`, and
  `wf_audio_cache_get_size` (`audio.h`).

### Peak generation (`peakgen.h`, `peakgen.c`)

- `waveform_ensure_peakfile(w, WfPeakfileCallback, user_data)`: async.
  The callback receives the peak file name, which the callback owns.
- `waveform_ensure_peakfile__sync(w)`: returns a newly allocated peak file
  path, or NULL.
- `waveform_peakgen(w, peakfile, WfCallback3, user_data)` and
  `waveform_peakgen_cancel(w)`.
- Private: `wf_peakgen__sync(wav, peakfile, WfPreview*, GError**)`.

### Worker (`worker.h`, `worker.c`, private)

- `wf_worker_init`, `wf_worker_push_job(worker, waveform, work, done, free,
  user_data)`, `wf_worker_cancel_jobs`.

### Promise (`promise.h`, `promise.c`)

- `AMPromise`, `PromiseVal`, `WfPromiseCallback`; `am_promise_new`,
  `am_promise_unref`, `am_promise_unref0`, `am_promise_add_callback`,
  `am_promise_resolve`, `am_promise_fail`, `am_promise_when`.

### Utilities (`utils.h`, `utils.c`, `debug.h`)

- `wf_get_filename_for_other_channel` (swaps `%L.`/`%R.` or `-L.`/`-R.`),
  `WF_NEW`, `wf_set_str`, `_g_source_remove0`. Private: `g_free0`,
  `g_list_free0`, `g_error_free0`, `call`.
- `wf_debug` (global debug level), `wf_debug_printf`, and `IF_WF_DEBUG`.

### Subdirectories

- [loaders](./loaders/EGM.md): `PeakLoader` implementations
  `wf_load_riff_peak` (the default) and `wf_load_ardour_peak`.

## Invariants

- `wf` is a lazily created process-wide singleton (`wf_get_instance()` in
  `global.c`). `waveform_construct()` and `waveform_set_peak_loader()` create
  it if it does not exist yet.
- Peak file path: `<cache_dir>/<md5(file URI)>.peak`. `cache_dir` is
  `$XDG_CACHE_HOME` when that variable is set (used as-is, without appending
  a `peak` subdirectory), and `~/.cache/peak` otherwise
  (`get_cache_dir`, `DEFAULT_USER_CACHE_DIR`). Relative `w->filename` values
  are resolved against the current working directory.
- A peak file is regenerated when it is missing or older than the audio file
  (mtime comparison, `wf_file_is_newer`). If `w->offline` is set, an existing
  peak file is used without regeneration.
- Peak file format: WAV, PCM S16LE. There is one peak frame per
  `WF_PEAK_RATIO` (256) audio frames, and each peak frame holds a positive
  value followed by a negative value per channel. Split stereo inputs
  (filename contains `%L`) produce a single stereo peak file
  (`wf_ff_peakgen_split_stereo`).
- Peak files are written to a temporary file in `g_get_tmp_dir()` first and
  then moved into place with `g_file_move(..., G_FILE_COPY_OVERWRITE)`.
- `waveform_load()` holds a single `priv->peaks` promise. Repeated calls only
  add callbacks, and generation starts once (guarded by `WAVEFORM_LOADING`
  or existing `peak.buf[0]`). Each promise callback is called exactly once,
  including callbacks added after the promise resolves.
- Removing `priv->peaks` (for example `waveform_set_file()` with a different
  filename) means the pending peak result is discarded. Setting the same
  filename again is ignored.
- `waveform_load_peak()` requires `ch_num <= WF_MAX_CH` and no prior
  `priv->peaks->error`. It returns early if `peak.buf[ch_num]` is already
  loaded, and sets `peaks->error` when zero peaks were loaded.
- Worker jobs hold a `GWeakRef` to the `Waveform`, not a strong reference.
  `work` runs on the worker thread. `done` and `free` run on the main loop
  (`g_timeout_add`). `done` is skipped if the job was cancelled, and receives
  NULL if the waveform has been finalized. The worker thread releases its
  temporary reference through `g_idle_add`, so finalization never happens on
  the worker thread.
- `waveform_peakbuf_regen()` and the audio worker job do not modify the
  `Waveform` (thread safety). Results are attached on the main thread in
  `waveform_load_audio_post`.
- Hi-res audio blocks overlap by `TEX_BORDER` and are indexed so that block
  `n` of the audio maps 1:1 to block `n` of rendering
  (`waveform_get_n_audio_blocks` uses `WF_SAMPLES_PER_TEXTURE`).
- The audio cache is bounded by `MAX_AUDIO_CACHE_SIZE` (`1 << 23` shorts).
  When it is full, the least recently used block (lowest `WfBuf16.stamp`)
  is evicted.
- A preview is generated only for files longer than `MIN_FRAMES_FOR_PREVIEW`
  (`65536 * 64` frames). The `WfPreview` is ref-counted, with one reference
  held by the waveform and one by the job.
- `waveform_get_n_channels()` returns at most 2. A filename containing `%L`
  whose `%R` counterpart exists is treated as 2 channels.

## Side Effects

- Filesystem: creates the cache directory (`g_mkdir_with_parents`, mode
  `0740`). Writes temporary peak files to `g_get_tmp_dir()` and moves them
  into the cache. After the first successful generation in a process, an idle
  callback deletes `*.peak` files in the cache directory whose mtime is more
  than 90 days old (`CACHE_EXPIRY_DAYS`, `_maintain_file_cache`).
- Reads audio files through `decoder/ad.h` (FFmpeg or libsndfile), reads peak
  files through `./loaders`, and reads `<filename>.rms` files.
- Threads: each `WfWorker` (`peakgen` in `peakgen.c`, `wf->audio_worker` in
  `audio.c`) starts one long-lived thread named `"file load thread"` on first
  use. Jobs pass through a `GAsyncQueue`.
- Main loop: `g_timeout_add` and `g_idle_add` are used for job completion,
  cache maintenance, and preview notifications. Signals `peakdata_ready`,
  `hires-ready`, and `preview` are emitted on the main thread.
- Global mutable state: `wf->peak_cache`, `wf->peak_mem_size`,
  `wf->audio.cache`, `wf->audio.mem_size`, `wf->audio.access_counter`, and
  `wf_debug`.
- Diagnostics: writes to stderr/stdout through `pwarn`, `perr`, `dbg`,
  `wf_debug_printf`, and `printf`.

## Verification

- Run: `make check`
