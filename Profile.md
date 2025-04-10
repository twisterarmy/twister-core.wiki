## Profile data

Typically, user data is created upon the first launch and stored in the home directory of the user who runs the `twisterd` process:

``` bash
/home/username/.twister
```
* to make this location visible in the [Nautilus](https://apps.gnome.org/en/Nautilus/) file manager, ensure that hidden files are visible by using the `Ctrl+H` keyboard shortcut

### ~/.twister contents

* `/blocks`, `/chainstate` - blockchain data
* `/database` - application state database
* `/html` - default location for the [twister-html](https://github.com/twisterarmy/twister-html) web UI, may not be here if `twisterd` has been launched with the `-htmldir` [argument](#cli-arguments)
* `debug.log` - contains recent RPC requests
* `peers.dat` - the known peers database, along with the current network state, could be useful for initial connection to old peers without working [DNS seeds](https://twisterarmy.github.io/network) (by copying it into the new `twister-core` profile)
* `twister.conf` - stores `twisterd` launch options used instead of some [CLI arguments](#cli-arguments)
* `twisterwallet.dat` - contains user private keys, it is same as `wallet.dat` in Bitcon, keep in safe place!
* `.lock` - prevents `twisterd` from being launched twice at the same time