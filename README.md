# tigr_mqtt

Sans-IO MQTT 3.1.1/5 packet primitives and a bounded client lifecycle state
machine. Transport, reconnect and authentication are caller-owned.

## Install

```powershell
daomai install tigr_mqtt
```

See [the documentation](mqtt/docs/README.md).

## Install

```sh
daomai install tigr_mqtt
```

## Import

```python
import mqtt
```

## Origin

redboltz/mqtt-protocol-core (MIT) and mqtt-protocol-core documentation

## Capabilities

- `encode_connect`, `encode_publish`, `encode_ping`: bounded MQTT packet
  encoders.
- `decode_packet`: strict remaining-length and payload decoder.
- `ClientSession`: common CONNECT/CONNACK/PUBLISH/PUBACK/SUBACK/PING lifecycle.

Runtime: DaoMai/Tigr on Windows x64; no third-party module dependencies. MQTT
transport, TLS, reconnect policy and authentication are caller-owned. Unsupported
packet types return an explicit error.
