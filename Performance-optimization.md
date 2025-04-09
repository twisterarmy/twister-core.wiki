If you are running a [public peer](Support-the-network#become-a-public-peer) or just using `twister-core` on a machine with limited resources, consider following these recommendations:

## CPU

### Peering

Do not follow too many accounts, especially RSS bots that produce massive feeds, as every message in the twister peer-to-peer network is a separate torrent that requires hash management.

### Mining

If you're a [network supporter](Support-the-network) and [mining blocks](Support-the-network#mine-blocks) on a powerful machine, take a look at the [twistead](https://github.com/twisterarmy/twisterad) tool, which provides the `--latency` option that hibernates the miner for a specified time in seconds as soon as a new block has been mined. If someone mines a block after the timeout expires, the daemon will continue to sleep.

## Disk

### Free additional space

Before continuing with the options below, try to search for large files inside the user profile under which you are running the `twister-core` service:

1. `su twister` - login your `twister-core` account
2. `find ~/.twister -type f -size +50M` - search for files larger than 50 MB
3. watch for `.log` files in results to clean up and prioritize their management
4. repeat steps 2-3 for the `/var/log/*` location

#### Clean up the profile cache

> [!IMPORTANT]
> This action is not recommended, as it drops peer exchange metadata and is useful only when you want to free up disk space without deleting the entire ~/profile directory!

In this case, you can try to remove the contents of the `~/.twister/swarm` folder (after running `systemctl stop twister-core`), as it may grow over time and take up a lot of disk space on older service nodes.

## Memory

### Limit memory usage for the twisterd process

> [!IMPORTANT]
> Low memory values may cause `twister-core` to become unresponsive to RPC requests or render your public peer unhelpful for the network!

To forcefully restrict memory resources for `twister-core` process, add the following options to the `systemd` service:

``` twister.service
[Service]
MemoryHigh=256M
MemoryMax=512M
MemorySwapMax=512M
```
* save and exit
* `systemctl daemon-reload` - do not forget to reload `systemd` configuration
* `systemctl restart twister` - restart service (where `twister` is your process name)