This wiki page temporarily supersedes the docs at https://guide.penumbra.zone/main/dev/ibc.html#updating-hermes-config-for-a-new-testnet, so we can document configs that are rapidly changing. As of v0.69.0, we support two testnet IBC setups for Penumbra:

* Penumbra testnet <-> Osmosis testnet
* Penumbra testnet <-> Noble testnet

### Accessing hermes environment
Hermes for the testnet is hosted on a VM accessible to PL team members.

1. Log into Hermes box: `ssh <username>@hermes.penumbra.zone`
2. `sudo systemctl stop hermes`
3. `sudo su -l www-data -s /bin/bash`
4. `cd /var/www/hermes`
5. Make sure this is the correct hash of the code you expect from the fork: https://github.com/penumbra-zone/hermes Do not hesitate to blow away the repo and clone again to make sure!
6. `cargo build -r`



### Updating hermes after a chain upgrade
When a chain upgrade occurs, we want to preserve existing IBC clients and channels. This maintenance uses the [genesis-restart](https://hermes.informal.systems/advanced/troubleshooting/genesis-restart.html?highlight=genesis%20restart#updating-a-client-after-a-genesis-restart-without-ibc-upgrade-proposal) functionality in Hermes, and requires the use of an "archive node," i.e. a node running the pre-upgrade version of the software. 

Info you'll need:

* chain id of counterparty chain, for `--host-chain`
* halt height of penumbra chain for `--restart-height`
* halt height + 1 for `--height`
* client-id on the counterparty chain, for `--client`
* archive node url for `--archive-address`

To get the client-id of the counterparty chain, first identify the channel on the Penumbra chain, then use cuiloa to inspect all channels and look up the counterparty client id https://cuiloa.testnet.penumbra.zone/ibc/channels 

0. Set up an archive node on the pre-upgrade chain, with the pre-upgrade version of pd, as described here: https://guide.penumbra.zone/node/pd/indexing-events.html#rebuilding-an-index-database-from-scratch
1. Run a one-off invocation to bridge the upgrade boundary, pointing at the archive node: `cargo run --release --bin hermes -- --config /var/www/config-penumbra-noble.toml update client --archive-address http://localhost:26657/ --restart-height 222200 --host-chain grand-1 --client 07-tendermint-257` (as described here https://hermes.informal.systems/advanced/troubleshooting/genesis-restart.html)
2. Then restart the normal hermes services.



### Pre-upgrade maintenance
Prior to a chain upgrade occurring, we may want to force a client update, to ensure that the channels stay open for the entirety of the trusting period window:

```
cargo run --release --bin hermes -- --config /var/www/config-penumbra-osmosis.toml update client --host-chain penumbra-testnet-deimos-8 --client 07-tendermint-4
cargo run --release --bin hermes -- --config /var/www/config-penumbra-noble.toml update client --host-chain grand-1 --client 07-tendermint-257
cargo run --release --bin hermes -- --config /var/www/config-penumbra-osmosis.toml update client --host-chain osmo-test-5 --client 07-tendermint-3518
cargo run --release --bin hermes -- --config /var/www/config-penumbra-noble.toml update client --host-chain penumbra-testnet-deimos-8 --client 07-tendermint-9
```

### Configuring hermes on a fresh chain
If you need to update Hermes, e.g. after a release, follow these steps:

0. Make sure the Penumbra deps are correct, they may need to be bumped.
1. Update config TOML file with appropriate chain id.
2. `cargo run --release --bin hermes -- --config /var/www/config-penumbra-osmosis.toml create channel --a-chain $PENUMBRA_TESTNET_CHAIN_ID --b-chain osmo-test-5 --a-port transfer --b-port transfer --new-client-connection`. Document that info! You'll need it to update the docs, e.g. https://guide.penumbra.zone/main/pcli/transaction.html#ibc-withdrawals
9. `exit` to drop back to normal user
10. `sudo vim /etc/systemd/system/hermes.service` and verify the config path is correct.
11. `sudo systemctl daemon-reload && sudo systemctl restart hermes`
12. Tail logs: `sudo journalctl -af -u hermes` 

Those steps are for the Osmosis setup. For noble, repeat the process with a unique config TOML file, and use the `hermes-noble` service. 