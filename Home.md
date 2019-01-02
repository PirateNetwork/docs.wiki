Welcome to the Pirate wiki!

## Migrate Funds to Sapling Address
### Linux and macOS (OSX)
- [Using `z_mergetoaddress` feature - Recommended to use first if you have less funds](https://github.com/PirateNetwork/docs/wiki/Use-z_mergetoaddress-to-migrate-your-funds-from-sprout-address-to-sapling-address)
- [Using `zmigrate` dapp](https://github.com/PirateNetwork/docs/wiki/Using-zmigrate-dApp-to-Migrate-Funds-from-Sprout-to-Sapling-Automatically)
- [Using `z_sendmeny` feature](https://github.com/PirateNetwork/docs/wiki/How-to-Migrate-Pirate-(ARRR)-from-sprout-address-to-sapling-address)
### Windows
- [Steps to zmigrate Pirate (ARRR) in Windows](https://github.com/PirateNetwork/docs/wiki/Use-zmigrate-Simple-UI-on-Windows)

## Other guides
- [Check Pirate debug.log file](https://github.com/PirateNetwork/docs/blob/master/how-to-check-pirate-debug-log-file.md)
- [Start a fresh wallet and import privkey](https://github.com/PirateNetwork/docs/blob/master/Start-a-fresh-wallet-and-import-privkey-WIF.md)

### Important Notes
- 15th February 2019 is the deadline, you must migrate all your sprout funds to sapling (after the deadline sprout addresses and their operations will be disabled)
- It can take few hours to complete (specially if you have tons of mined funds in small utxo sizes)
- Make sure not to close the daemon aggressively in the middle of migration process
- If you run the stop command, it will finish the current operation, then the daemon will stop
- Once the process finishes you will see notification message in console
- Press `Enter` button on your keyboard to Finish.

### `zmigrate` best practices
- Finish the process as soon as you can, don't leave it for later
- Once you are done with migrating the funds, take a backup of the private key of your sapling address(s)
- Stop the daemon
- [Backup the wallet.dat file](https://support.komodoplatform.com/en/support/solutions/articles/29000025198-how-to-backup-restore-komodo-or-assetchain-wallet-dat) first in a safe place then delete it from data dir
- Start the wallet again
- Import the sapling address(s)'s private key and start a fresh wallet
