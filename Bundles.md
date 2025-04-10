## Desktop bundles

At this moment, twister does not provide stable bundles, and the best practice is to [build twister-core from the source](https://github.com/twisterarmy/twister-core#compiling).

But some experimental _all-in-one_ builds (that include [twister-core](https://github.com/twisterarmy/twister-core) and [twister-html](https://github.com/twisterarmy/twister-html)) are already available by the community.

### Flatpak

Flatpak is the best option if you want to try twister p2p from the sandbox, without building `twister-core` from source.

* [Flatpak](https://github.com/twisterarmy/twister), [RC](https://github.com/twisterarmy/flathub/tree/twister-bundle) - in development: some features, such as mining and DHT, are not yet working properly

### Debian / Ubuntu

> [!NOTE]
> The options below are not recommended, as depend on old libraries, but could be useful for some older systems.

Following DEB packages may work on the older LTS releases, with preinstalled [dependencies](https://github.com/twisterarmy/twister-core/blob/twisterarmy/doc/building-on-ubuntu-debian.md#dependnencies) ( require `libboost 1.74.0` on a board):

* [amd64/deb (Jul 10, 2022)](https://github.com/twisterarmy/twister-core/releases/download/twisterarmy-1.2/twister-amd64.deb)
* [armhf/deb (Dec 25, 2021)](https://github.com/twisterarmy/twister-core/releases/download/twisterarmy-1.1/twister-armhf.deb)