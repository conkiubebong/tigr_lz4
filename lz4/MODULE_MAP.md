# Module map

## Scope

LZ4 raw block decoding follows the token/literal/offset/match format. Frame
helpers use the LZ4 frame magic and independent stored blocks, with bounded
output and strict truncation checks.

## Upstream references

- `PSeitz/lz4_flex`, MIT: safe block and frame behavior.
- `pierrec/lz4`, BSD-3-Clause: Go interoperability and frame vectors.
- LZ4 block and frame format specifications are normative.
