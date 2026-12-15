# Quick start

Use `block_decompress` for raw blocks and `frame_decompress` for `.lz4` frame
bytes. `frame_compress` creates interoperable independent stored blocks while
the encoder is intentionally kept allocation-bounded.
