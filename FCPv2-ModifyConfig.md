**ModifyConfig** tells the Freenet node to adjust its configuration.

The node will reply with a [[ConfigData|FCPv2-ConfigData]] message which can be used to control that the configuration was modified.

### Example

    ModifyConfig
    Identifier=modify-config-0001
    node.opennet.enabled=true
    EndMessage

### Details

| Field | Possible values | Mandatory | Default | Description |
| ----- | --------------- | --------- | ------- | ----------- |
| Identifier | | No | | An identifier that will be set on the [[ConfigData\|FCPv2-ConfigData]] reply, if set. |
| \<option name\> | any option name | No | | Option that will be modified in the node’s configuration. Repeatable. |