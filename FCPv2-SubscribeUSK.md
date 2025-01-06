**SubscribeUSK** creates a subscription to a USK, enabling an FCP client to be notified on updates.

Once the USK has been subscribed to, a [[SubscribedUSK|FCPv2-SubscribedUSK]] message is sent. When updates for the subscribed USK are found, a [[SubscribedUSKUpdate|FCPv2-SubscribedUSKUpdate]] message is sent with details.

### Example

    SubscribeUSK
    Identifier=subscribe-usk-0001
    URI=KSK@gpl.txt
    DontPoll=true
    IgnoreUSKDatehints=true
    EndMessage

### Details

| Field | Possible values | Mandatory | Default | Description |
| ----- | --------------- | --------- | ------- | ----------- |
| Identifier | any string | Yes | n/a | The identifier of the request. |
| URI | a Hyphanet URI | Yes | n/a | The URI to send to the peer. |
| DontPoll | [true, false] | No | false | If `true`, the node will not actively look for updates. |
| SparsePoll | [true, false] | No | false | (Ignored if `DontPoll` is `false`.) |
| PriorityClass | [0, 1, 2, 3, 4, 5, 6] | No | 4 | Priority of the requests. |
| PriorityClassProgress | [0, 1, 2, 3, 4, 5, 6] | No | One class above `PriorityClass` | Priority of the progress requests. |
| RealTimeFlag | [true, false] | No | false | |
| IgnoreUSKDatehints | [true, false] | No | false | |
