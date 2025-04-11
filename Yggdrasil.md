[Yggdrasil](https://yggdrasil-network.github.io/) is a decentralized IPv6 overlay network that offers an additional layer of privacy for peer-to-peer connections.

According to the original [README](https://github.com/yggdrasil-network/yggdrasil-go#introduction):

> Yggdrasil is an early-stage implementation of a fully end-to-end encrypted IPv6 network. It is lightweight, self-arranging, supported on multiple platforms and allows pretty much any IPv6-capable application to communicate securely with other Yggdrasil nodes. Yggdrasil does not require you to have IPv6 Internet connectivity - it also works over IPv4.

## Usage purposes

Like Tor, Yggdrasil can be useful in situations where you want to hide your real IP address from other (twister) peers or run a public peer (accessible to other twister nodes connected to the Yggdrasil network) without needing a dedicated Internet IP address and port forwarding.

Unlike Tor, Yggdrasil is not designed for anonymization, but it can enhance your routing capabilities when combined with technologies like Tor and I2P.

## How to use

If you are using `twister-core` from the [twisterarmy branch](https://github.com/twisterarmy/twister-core), no additional steps are needed, as it already has the IPv6 enabled out of the box.

However, if you are using the `twister-core` from the [miguelfreitas branch](https://github.com/miguelfreitas/twister-core), you must first configure twister with the option `--enable-ipv6` (see `./configure --help` for details) and then rebuild `twisterd`.

## Connect twister peers with Yggdrasil

By launching `twisterd` without additional arguments, you will be able to connect to all network adapters, including the Yggdrasil one.

If you don't see any connections from the `0200::/7` range yet, visit the [community website](https://twisterarmy.github.io/network#public-peers) and find any peer from the list. After that, copy its `[host]:port` into the `Force connection to peer` field on the web UI [Network page](http://127.0.0.1:28332/network.html).

## See also

* [yggstack](https://github.com/yggdrasil-network/yggstack) - access Yggdrasil through SOCKS proxy without exposing your interface to the network
* [yggmail](https://github.com/neilalexander/yggmail) - end-to-end encrypted email for the mesh networking age