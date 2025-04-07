## Public peer

Assist newcomers in discovering other peers by open following ports:

* `28333` - TCP
* `29333` - TCP + UDP
* `4433` - SSL (optional)
* `4434` - SSL (optional)

> [!IMPORTANT]
> * `TCP` / `UDP` ports are random by default; use also `-port=PORT_NUMBER` on `twisterd` startup to make it static
> * use `-public_server_mode` argument on `twisterd` startup to limit JSON-RPC execution to public/safe commands only ([note](https://github.com/twisterarmy/twister-html/issues/43))

To open the specified ports on Debian-based systems, use:

``` bash
sudo ufw allow PORT_NUMBER
```

## Miner

Mine blocks and promote your services! This operation aims to store network meta-information on the blockchain.

> [!NOTE]
> * twister ecosystem does not have an internal currency or market cost!
> * in contrast to regular publications distributed via the DHT, the mining process allows your promotional message to be permanently saved on the blockchain