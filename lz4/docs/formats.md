# Block and frame safety

Malformed offsets, truncated literal/match lengths, invalid magic/flags and
output-limit violations return errors. The decoder copies overlapping matches
one byte at a time, as required by LZ4 semantics.
