Work in progress please help to update.

For a tutorial on creating a full fledged plugin with web-interface, see the [[Plugin Development Tutorial]].

## Getting started

We'll start by examining the [[HelloWorld]] plugin. The source of this plugin can be found lower on this page.

A plugin is created by implementing various `FredPlugin*` interfaces. The most important ones are listed here. But more can be found in `freenet.pluginmanager`.

* [freenet.pluginmanager.FredPlugin](https://github.com/freenet/fred/blob/next/src/freenet/pluginmanager/FredPlugin.java)
* [freenet.pluginmanager.FredPluginHTTP](https://github.com/freenet/fred/blob/next/src/freenet/pluginmanager/FredPluginHTTP.java)
* [freenet.pluginmanager.FredPluginThreadless](https://github.com/freenet/fred/blob/next/src/freenet/pluginmanager/FredPluginThreadless.java)
* [freenet.pluginmanager.FredPluginL10n](https://github.com/freenet/fred/blob/next/src/freenet/pluginmanager/FredPluginL10n.java)
* [freenet.pluginmanager.FredPluginVersioned](https://github.com/freenet/fred/blob/next/src/freenet/pluginmanager/FredPluginVersioned.java)
* [freenet.pluginmanager.FredPluginRealVersioned](https://github.com/freenet/fred/blob/next/src/freenet/pluginmanager/FredPluginRealVersioned.java)

For the [[HelloWorld]] plugin, only [FredPlugin](https://github.com/freenet/fred/blob/next/src/freenet/pluginmanager/FredPlugin.java) is implemented. The [FredPlugin](https://github.com/freenet/fred/blob/next/src/freenet/pluginmanager/FredPlugin.java) interface takes care that `runPlugin()` is be called when the plugin gets loaded and `terminate()` will be called when it is removed or when the node shuts down.

The first thing you want to do when your runPlugin() gets called is saving your [PluginRespirator](https://github.com/freenet/fred/blob/next/src/freenet/pluginmanager/PluginRespirator.java). The [PluginRespirator](https://github.com/freenet/fred/blob/next/src/freenet/pluginmanager/PluginRespirator.java) is your starting point in communicating with the node.

Then we'll print the `Heartbeat` to `System.err` and wait 1 second as long as the boolean `goon` is `true`. This message ends up in `wrapper.log` in the directory of your node. On linux you can watch the messages with `tail -F /directory/of/node/wrapper.log`.

When the node shuts down or your plugin gets unloaded terminate is `called()`. As we don't want to do any stuff after being asked to terminate we kill the loop by making goon false.

This is all that's needed to create a basic plugin. The whole source:

```
  package plugins.HelloWorld;
  import freenet.pluginmanager.*;
  import java.util.Date;
  public class HelloWorld implements FredPlugin {
    private volatile boolean goon = true;
    PluginRespirator pr;
    public void terminate() {
      goon = false;
    }
    public void runPlugin(PluginRespirator pr) {
      this.pr = pr;
      while(goon) {
        System.err.println("Heartbeat from HelloWorld-plugin: " + (new Date()));
        try {
          Thread.sleep(1000);
        } catch (InterruptedException e) {
            // Who cares ?
        }
      }
    }
  }
```

## Fetching

You must
* Create an instance of [HighLevelSimpleClient](https://github.com/freenet/fred/blob/next/src/freenet/client/HighLevelSimpleClient.java) from [PluginRespirator](https://github.com/freenet/fred/blob/next/src/freenet/pluginmanager/PluginRespirator.java): `HighLevelSimpleClient hlsc = pr.getHLSimpleClient();`
* Create an instance of [FetchResult](https://github.com/freenet/fred/blob/next/src/freenet/client/FetchResult.java)
* use `hlsc.fetch(new FreenetURI("CHK@..."))` to return you your `FetchResult`

Watch for the [FetchException](https://github.com/freenet/fred/blob/next/src/freenet/client/FetchException.java) from that function, it can mean that the redirect was encountered, simple test `if (e.newURI != null)` will tell you if the Exception is an actual error.

## Inserting

(coming soon)

See also
* [[HelloWorld]]

[[Category:Applications]]
