# Module map

## Capabilities

| Capability | Public API | Verified target |
| --- | --- | --- |
| MQTT packet encoding | `encode_connect`, `encode_publish`, `encode_ping` | windows-x64 |
| Bounded packet decoding | `decode_packet` | windows-x64 |
| Client lifecycle | `ClientSession` | windows-x64 |

Public import: `mqtt`; install with `daomai install tigr_mqtt`. Direct
dependencies: none. MQTT 3.1.1/5 common flows are covered; unsupported packet
types are rejected explicitly.

## Scope

The module implements a transport-independent MQTT packet core for common
CONNECT, CONNACK, PUBLISH, PUBACK, SUBACK, PING and DISCONNECT flows.

## Upstream references

- `redboltz/mqtt-protocol-core`, MIT: sans-IO packet and state-machine design.
- `eclipse/paho.mqtt.golang`, EPL-2.0/BSD-style bundled notices: client
  interoperability behavior. No Paho source is copied.
- MQTT 3.1.1 and MQTT 5.0 specifications are the normative references.
