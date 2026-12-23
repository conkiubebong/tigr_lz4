# tigr_lz4 documentation

- [Quick start](quick-start.md)
- [Block and frame safety](formats.md)

## Files of any size

`lz4.files`: `lz4_file_info(path)`, `lz4_file_decompress(src, dst)` and `lz4_file_compress(src, dst, info, jobs)` (frame and legacy formats; pass the `info` of the original to keep its format). With `jobs > 1`, `main` must call `lz4_worker(args)` first.
