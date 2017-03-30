## Basic configuration

The basic configuration of Freenet is done through the configuration menu of the Freenet web interface, [[fproxy]].

## The first-time wizard

Upon starting up your Freenet node for the first time, you will be greeted by a configuration wizard.  Your Freenet node will not work until you have completed this wizard.  If you are unsure which option is best, leave the default values if applicable, and/or [[ask for help|contact]].  All the settings can be changed at a later date if needed.

## Connecting to the network

Freenet nodes connect to each other in 2 different ways: Via the [[Darknet]], where you only connect to trusted friends, and via the [[Opennet]], where you automatically connect to random strangers. The Darknet approach is inherently much more secure than the Opennet because you only exchange traffic with people you trust. You can connect to the Freenet network in both modes simultaneously.

### Connecting to the Opennet

The first-time wizard will either enable or disable Opennet depending on your security levels. Opennet is fully automatic, and will automatically connect to a number of peers suitable for your setup. This, for example, means that the number of Opennet peers will decrease when you add Darknet peers (because Darknet peers are considered more secure), and the number of Opennet peers will increase when you allow Freenet to use more bandwidth.

### Connecting to the Darknet

To connect to a friend via the Darknet, you need to exchange [[node references|node-reference]] with each other. You can find your node reference and add your friend's at the "Friends" page in [[fproxy]].
