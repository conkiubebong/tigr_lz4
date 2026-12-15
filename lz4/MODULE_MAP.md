# Module map

## Capabilities

| Capability | Public API | Verified target |
| --- | --- | --- |
| Raw block codec | `block_compress`, `block_decompress` | windows-x64 |
| LZ4 frame codec | `frame_compress`, `frame_decompress` | windows-x64 |

Public import: `lz4`; install with `daomai install tigr_lz4`. Direct
dependencies: none. Independent blocks are supported; linked dictionaries are
not exposed.

## Scope

LZ4 raw block decoding follows the token/literal/offset/match format. Frame
helpers use the LZ4 frame magic and independent stored blocks, with bounded
output and strict truncation checks.

## Upstream references

- `PSeitz/lz4_flex`, MIT: safe block and frame behavior.
- `pierrec/lz4`, BSD-3-Clause: Go interoperability and frame vectors.
- LZ4 block and frame format specifications are normative.
