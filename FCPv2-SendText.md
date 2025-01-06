**SendText** sends a text message to a darknet peer node. The text of the message is sent as UTF-8-encoded payload.

Once the message has been sent to the peer, the node will reply with a [[SentPeer|FCPv2-SentPeer]] message.

If the peer node cannot be found, an [[UnknownNodeIdentifier|FCPv2-UnknownNodeIdentifier]] message is sent. If the peer is not a darknet peer, a [[ProtocolError|FCPv2-ProtocolError]] with error code `DARKNET_ONLY` is sent.

### Example

    SendText
    Identifier=send-text-0001
    NodeIdentifier=other.node:1234
    DataLength=10
    Data
    HelloWorld

### Details

| Field | Possible values | Mandatory | Default | Description |
| ----- | --------------- | --------- | ------- | ----------- |
| Identifier | any string | No | | The identifier of the request. |
| NodeIdentifer | `<name>`/`<identity>`/`<ip>`:`<port>` | Yes | n/a | The identifier of the peer node to send the message to. |
| DataLength | integer \> 0 | Yes | n/a | The length of the message payload. |
