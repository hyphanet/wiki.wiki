GetNode asks the Freenet node for it's node reference and possibly node statistics.

See [[NodeData|FCPv2-NodeData]] for the corresponding response.

### Example

    GetNode
    WithPrivate=true
    WithVolatile=false
    EndMessage

### Details

| Field | Possible values | Mandatory | Default | Description |
| ----- | --------------- | --------- | ------- | ----------- |
| Identifier |            | No        |         |             |	
| GiveOpennetRef | [true,false] | No | false | If set true, the Opennet node reference is returned rather than the Darknet node reference. Available since 1044. |
| WithPrivate | [true,false] | No | false | If set true, the private-to-the-nodes fields be included with the returned node reference |
| WithVolatile | [true,false] | No | false | If set true, the volatile statistical information will be included in the returned fieldset |
