`ModifyPeer` modifies settings for a given peer of your Freenet [[node]].

See [[Peer]] for the corresponding response. 

In case the of an invalid node identifier, the node replies with an [[UnknownNodeIdentifier|FCPv2-UnknownNodeIdentifier]] message.

### Example

    ModifyPeer
    NodeIdentifier=[UB] UberNode
    IsDisabled=true
    EndMessage

### Details

| Field	         | Possible values |	Mandatory |	Default	| Description |
|----------------|-----------------|--------------|-------------|-------------|
| NodeIdentifier | `<name>`/`<identity>`/`<ip>`:`<port>` | Yes | | The node name, identity or IP:port pair of the peer to be modified. |
| AllowLocalAddresses | true/false |	No | not set | The peer identified by the given NodeIdentifier is set allowLocalAddresses or not accordingly. |
| IsDisabled | true/false | No | not set | The peer identified by the given NodeIdentifier is enabled or disabled accordingly. |
| IsListenOnly | true/false | No | not set | If set, the peer identified by the given NodeIdentifier is set ListenOnly or not accordingly. |
| IsBurstOnly | true/false | No | not set | If set, the peer identified by the given NodeIdentifier is set BurstOnly or not accordingly. |
| IgnoreSourcePort | true/false | No | not set | If set, ignore the detected source of the peer identified by the given NodeIdentifier. |