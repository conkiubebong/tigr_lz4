# tigr_lz4

Bounded LZ4 raw-block decoding and interoperable frame handling for Tigr.
Frame encoding uses independent stored or greedy-compressed blocks; the decoder
accepts both forms and validates bounds.

See [the documentation](lz4/docs/README.md).

## Install

```sh
daomai install tigr_lz4
```

## Import

```python
import lz4
```

## Origin

PSeitz/lz4_flex (MIT) and pierrec/lz4 (BSD-3-Clause)
