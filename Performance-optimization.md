If you are running a public peer on a machine with limited resources, consider following these recommendations:

## CPU

Do not follow too many accounts, especially RSS bots that produce massive feeds, as every message in the twister peer-to-peer network is a separate torrent that requires hash management;

## Disk

Feel free to clean up the `~/.twister/swarm` folder, as it may grow over time

## Memory

To forcefully restrict memory resources for `twister-core` process, add the following options to the `systemd` service:

```
[Service]
MemoryHigh=256M
MemoryMax=512M
MemorySwapMax=512M
```