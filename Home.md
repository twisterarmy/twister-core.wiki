# About twister-core

[twister-core](https://github.com/miguelfreitas/twister-core#what-is-twister) is the primary twister p2p application, released by [Miguel Freitas](https://github.com/miguelfreitas) in 2013.

According to the original [README](https://github.com/miguelfreitas/twister-core#what-is-twister):

> User registration and authentication is provided by a bitcoin-like network, so it is completely decentralized (does not depend on any central authority).\
> Post distribution uses kademlia DHT network and bittorrent-like swarms, both are provided by libtorrent.\
> Both Bitcoin and libtorrent versions included here are highly patched and do not interoperate with existing networks (on purpose).

Since twister is peer-to-peer software, it requires either a local (or a remote) peer application called [twister-core](https://github.com/twisterarmy/twister-core) and [twister-html](https://github.com/twisterarmy/twister-html) web UI client to interact with it using a web browser.

## Current status

According to the [announcement](http://twister.net.co/archives/617), on June 25, 2020, official project maintenance was discontinued, but the network remains active as it does not require centralized servers. Since 2021, development has been maintained by the [community](https://twisterarmy.github.io/).

## Requirements

* CPU architectures: amd64, ARM
* RAM: 1024 Mb
* Disk:
  * build with dependencies: [529 Mb](https://github.com/twisterarmy/twister-core/issues/15#issuecomment-2781573423)
  * profile data: ~512 Mb in 2025 (depending on subscriptions)
* Bandwidth: depends on the network activity, at this moment - about 2 Gb per month

## Install options

The simplest way to get started is to use the latest [Flatpak bundle](https://github.com/twisterarmy/twister). To build from source, you will want to follow the instructions, depending on your system.