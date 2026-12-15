# Quick start

Use `encode_connect`, `encode_publish` and `encode_ping` to create bytes for a
transport. Feed received bytes to `decode_packet`; it reports partial input or
a stable error instead of trapping.
