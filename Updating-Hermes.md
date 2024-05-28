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

### Configuring hermes on a fresh chain
If you need to update Hermes, e.g. after a release, follow these steps:

0. Make sure the Penumbra deps are correct, they may need to be bumped.
1. Update config TOML file with appropriate chain id.
2. `cargo run --release --bin hermes -- --config config-penumbra-osmosis.toml create channel --a-chain $PENUMBRA_TESTNET_CHAIN_ID --b-chain osmo-test-5 --a-port transfer --b-port transfer --new-client-connection`. Document that info! You'll need it to update the docs, e.g. https://guide.penumbra.zone/main/pcli/transaction.html#ibc-withdrawals
9. `exit` to drop back to normal user
10. `sudo vim /etc/systemd/system/hermes.service` and verify the config path is correct.
11. `sudo systemctl daemon-reload && sudo systemctl restart hermes`
12. Tail logs: `sudo journalctl -af -u hermes` 

Those steps are for the Osmosis setup. For noble, repeat the process with a unique config TOML file, and use the `hermes-noble` service. 


