Remote running is useful in cases where you want to access twister from a mobile device or support the network by launching a public peer with a web UI.

## Autosetup tool

The simplest way to get started on Debian systems is by using the [twister-cli-installer](https://github.com/twisterarmy/twister-cli-installer) script. It provides guiding questions that helps you to build the `twister-core`, `twister-html`, and set up a self-signed TLS certificate for secure connection using the HTTPS protocol.

## Manual setup

Login to the remote server as `root` with SSH:

``` bash
ssh root@hostname
```

Open `28332` port for the remote access:

``` bash
ufw allow from <specified_ip> to any port 28332
```

> [!NOTE]
> The port may be different if you are running `twisterd` with a custom `-rpcport` argument value

> [!TIP]
> If you have a dynamic client IP, take a look at [Yggdrasil](https://yggdrasil-network.github.io/), which allows you to generate a permanent static IPv6 address for the local network and whitelist it in the firewall rules; in this case, you may also skip the TLS connection setup, as Yggdrasil encrypts all traffic, including plain HTTP traffic that comes through its tun interface.

Create separated system user for `twisterd` process:

``` bash
useradd -m twister
```