## Chain upgrades in Penumbra

Occasionally the project will make consensus-breaking changes to the protocol. In order for these changes to land on the network, a chain upgrade must be performed.

## Upgrade process abstractly
At a high level, the upgrade process consists of:

1. Governance proposal submitted, specifying explicit chain height for halt to occur.
2. Governance proposal passes.
3. Chain reaches specified height `n`, nodes stop generating blocks.
4. Manual upgrade is performed on each validator and fullnode:
  1. Export state (as backup)
  2. Install the new version of pd.
  3. Upgrade state via `pd upgrade`.
  4. Copy a few files and directories around, clean up CometBFT state.
  5. Restart node.

Depending on the deployment environment, these steps can differ considerably. 

### Testing an upgrade on local devnet
Here we document how to test upgrade behavior on your local workstation. 

1. `pd testnet generate --epoch-duration 50 --voting-proposal-blocks 100` to create the network. Shorter epochs means stake bonds faster, and shorter voting periods mean you don't have to wait the default 24h.
2. Stand up the network in your usual way.
3. List validators: `pcli q validator list`
4. Delegate: `pcli tx delegate --to <VALIDATOR_ID> <AMOUNT>`. You want to make sure that your amount is a majority of stake on the devnet, so that your single vote is enough to pass the proposal.
5. Create proposal for an upgrade: `pcli tx proposal template upgrade-plan > upgrade.toml`. Edit that file to specific a height that's greater than the current height + the voting period, but not so far in the future you don't want to wait around for it.
6. Submit the proposal: `pcli tx proposal submit --file upgrade.toml`.
7. Wait for stake to be bonded; monitor with `pcli q chain info -v` (look for epoch rollover).
8. Vote yes: `pcli tx vote yes --on 0` (we assume id is 0 because this is a devnet).
9. Wait for proposal to pass; check with `pcli q governance proposal 0 state`.

Once it passes, wait for the chain to halt. You should see in the pd logs: `ERROR penumbra_app::app: chain is halted, refusing to restart!` Then proceed with the migration steps.



### Performing an upgrade on k8s deployment
Here we document how the upgrade should be performed on the k8s setup used by Penumbra Labs. We assume that a governance proposal has already been passed and the chain halted. At least one validator will CrashLoop. Check the logs for this message: `ERROR penumbra_app::app: chain is halted, refusing to restart!` To perform an upgrade, start with the validators. 

1. Edit the deployment, e.g. `kubectl edit deployment penumbra-devnet-val-0`, and modify the `command:` for both `pd` and `cometbft` containers to be `sleep infinity`. This will allow the pods to exist, with their volumes mounted, but without touching the on-disk storage.
2. Shell into the `pd` container within the pod, e.g. `kubectl exec -it penumbra-devnet-val-0-56fc8dcd7d-cjwks -c pd -- bash` 
3. Run the export: `pd export --home /penumbra-config/penumbra-devnet-val-0/node0/pd --export-path /penumbra-config/penumbra-devnet-val-0/full_node_state`
4. Back up the dir `mv /penumbra-config/penumbra-devnet-val-0/node0/pd /penumbra-config/penumbra-devnet-val-0/backup_dir`
5. Exit the shell, and edit the deployment again, this time modifying the tag on the container image to be the new version, e.g. `ghcr.io/penumbra-zone/penumbra:vX.Y.Z`.
6. Shell into the `pd` container again, run the upgrade: `pd upgrade --upgrade-path /penumbra-config/penumbra-devnet-val-0/full_node_state/`. Make note of the genesis time logged. **You must provide the exact genesis time for the other nodes to upgrade.** Look for a log message like `pd::upgrade: no genesis time provided, detecting a testing setup now=2023-12-09T00:08:24.225277473Z`. Copy the value after `now=`.
7. Move the upgraded state into place: `mkdir /penumbra-config/penumbra-devnet-val-0/node0/pd && mv /penumbra-config/penumbra-devnet-val-0/full_node_state/rocksdb /penumbra-config/penumbra-devnet-val-0/node0/pd/`
8. To copy the CometBFT files, we lack sufficient perms in the pd context. So edit the deployment again, and set spec.container[pd].securityContext.runAsUser=0. Then shell back into pd container and run: `cp /penumbra-config/penumbra-devnet-val-0/full_node_state/genesis.json /penumbra-config/penumbra-devnet-val-0/node0/cometbft/config/genesis.json && cp /penumbra-config/penumbra-devnet-val-0/full_node_state/priv_validator_state.json /penumbra-config/penumbra-devnet-val-0/node0/cometbft/data/priv_validator_state.json`
9. Then we clean up the old CometBFT state: `find /penumbra-config/penumbra-devnet-val-0/node0/cometbft/data/ -mindepth 1 -maxdepth 1 -type d -exec rm -r {} +`
10. Finally, exit the shell, and re-edit the deployment one last time, restoring the original `command:` lines for pd and cometbft, and also dropping the `runAsUser=0` arg.

Then repeat the process for all validators, then all fullnodes. 