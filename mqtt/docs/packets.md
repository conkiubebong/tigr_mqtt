# Packet safety

The decoder bounds MQTT's variable remaining length, rejects malformed QoS and
short control packets, and never reads past the supplied buffer. The current
core covers common client flows; unsupported packet types return
`unsupported-packet` so callers can close or negotiate explicitly.
