# Quick start

Use `block_decompress` for raw blocks and `frame_decompress` for `.lz4` frame
bytes. `frame_compress` chooses independent compressed blocks when they are
smaller and falls back to stored blocks for incompressible data.
