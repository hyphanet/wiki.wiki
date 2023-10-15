WatchGlobal makes the Global Queue of inserts and retrievals visible or invisible to the client. 

## Example

```
WatchGlobal
Enabled=true
VerbosityMask=1
EndMessage
```

## Fields

| Field | Allowed Values | Default | Description |
| --- | --- | --- | --- |
| FCPVersion | 2.0 | The version of FCP being utilized for this connection. |
| Node | Fred |
| Enabled 	|[true,false] 	| true 	| Enables or disables global queue visibility. |
| VerbosityMask |	Bitmask 	|	All bits enabled 	| A bitmask to specify the level of messages. A value of 1 will only let through the basic completion and SimpleProgress messages. |

http://web.archive.org/web/20160817050512/https://wiki.freenetproject.org/FCPv2/WatchGlobal