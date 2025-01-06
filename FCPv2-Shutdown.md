**Shutdown** instructs the Hyphanet node to initiate a shutdown.

When the shutdown has been initiated, a [[ProtocolError|FCPv2-ProtocolError]] message with error code `SHUTTING_DOWN` is sent.

### Example

    Shutdown
    EndMessage

### Details

This message does not have any parameters.