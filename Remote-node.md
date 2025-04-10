Remote running is useful in cases where you want to access twister from a mobile device or support the network by launching a public peer with a web UI.

## Setup with CLI tool

The simplest way to get started on Debian systems is by using the [twister-cli-installer](https://github.com/twisterarmy/twister-cli-installer) script. It provides guiding questions that helps you to build the `twister-core`, `twister-html`, and set up a self-signed TLS certificate for secure connection using the HTTPS protocol.

## Manual setup

Login to the remote server as `root` with SSH:

``` bash
ssh root@hostname
```

Open `28332` port for the remote access:

``` bash
ufw allow from EXPECTED_REMOTE_IP to any port 28332
```
* replace `EXPECTED_REMOTE_IP` with your value

> [!NOTE]
> The port may be different if you are running `twisterd` with a custom `-rpcport` argument value

> [!TIP]
> If you have a dynamic client IP, take a look at [Yggdrasil](https://yggdrasil-network.github.io/), which allows you to generate a permanent static IPv6 address for the local network and whitelist it in the firewall rules; in this case, you may also skip the TLS connection setup, as Yggdrasil encrypts all traffic, including plain HTTP traffic that comes through its tun interface.

Create separated system user for `twisterd` process:

``` bash
useradd -m twister
```

Then login to it:

``` bash
su twister
```

> [!NOTE]
> Make sure you are in the `/home/twister` directory to continue

Generate self-signed SSL certificate:

``` bash
openssl req -x509\
            -newkey rsa:4096\
            -keyout /home/twister/.twister/key.pem\
            -out /home/twister/.twister/cert.pem\
            -days 365 -nodes
```
* with the example above, you will want to create a new certificate after `365` days!

Edit your `/home/twister/.twister/twister.conf` file:

```
rpcallowip=EXPECTED_REMOTE_IP
rpcuser=RPC_USER_NAME
rpcpassword=RPC_PASSWORD
rpcsslcertificatechainfile=/home/twister/.twister/cert.pem
rpcsslprivatekeyfile=/home/twister/.twister/key.pem
rpcssl=1
```
* replace `EXPECTED_REMOTE_IP`, `RPC_USER_NAME`, `RPC_PASSWORD` with your values
* if you have a dynamic client IP, you may use `*` as the `rpcallowip` value, but this option is not recommended without additional firewall rules!

> [!CAUTION]
> The `RPC_USER_NAME` and `RPC_USER_NAME` values are not same as your twister public and private keys - never use the latter outside your local client!

> [!IMPORTANT]
> For the RPC login, feel free to generate any credentials you like and it's better to make the values stronger than something like `qwerty`!