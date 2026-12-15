# Module map

## Scope

The module implements a transport-independent MQTT packet core for common
CONNECT, CONNACK, PUBLISH, PUBACK, SUBACK, PING and DISCONNECT flows.

## Upstream references

- `redboltz/mqtt-protocol-core`, MIT: sans-IO packet and state-machine design.
- `eclipse/paho.mqtt.golang`, EPL-2.0/BSD-style bundled notices: client
  interoperability behavior. No Paho source is copied.
- MQTT 3.1.1 and MQTT 5.0 specifications are the normative references.
