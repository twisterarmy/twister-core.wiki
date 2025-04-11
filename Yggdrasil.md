[Yggdrasil](https://yggdrasil-network.github.io/) is a decentralized IPv6 overlay network that offers an additional layer of privacy for peer-to-peer connections.

According to the original [README](https://github.com/yggdrasil-network/yggdrasil-go#introduction):

> Yggdrasil is an early-stage implementation of a fully end-to-end encrypted IPv6 network. It is lightweight, self-arranging, supported on multiple platforms and allows pretty much any IPv6-capable application to communicate securely with other Yggdrasil nodes. Yggdrasil does not require you to have IPv6 Internet connectivity - it also works over IPv4.

## Usage purposes

Like Tor, Yggdrasil can be useful in situations where you want to hide your real IP address from other (twister) peers or run a public peer (accessible to other twister nodes connected to the Yggdrasil network) without needing a dedicated Internet IP address and port forwarding.

Unlike Tor, Yggdrasil is not designed for anonymization, but it can enhance your routing capabilities when combined with technologies like Tor and I2P.

## See also

* [yggstack](https://github.com/yggdrasil-network/yggstack) - access Yggdrasil through SOCKS proxy without exposing your interface to the network
* [yggmail](https://github.com/neilalexander/yggmail) - end-to-end encrypted email for the mesh networking age