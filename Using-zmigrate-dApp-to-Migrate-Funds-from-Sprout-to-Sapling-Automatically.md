## Step 1: Start Pirate in native mode
- Download and run latest Agama from [here](https://github.com/KomodoPlatform/Agama/releases/tag/multios-0.3.2a) (Select the installer if you want to install it or use the portable version to start Agama immediately)
- Make sure you have fully synced and 100% blockchain database downloaded
- Keep Agama running until you finish with the migration at the next step

## Step 2: Migrate
### Linux:
Open a terminal window and type the following one by one and use your Sapling address.
```
cd ~
wget https://github.com/PirateNetwork/komodo/releases/download/beta-0.3.1/komodo-zmigrate-beta-linux.tar.xz
tar xf komodo-zmigrate-beta-linux.tar.xz
cd komodo-zmigrate-beta-linux
./pirate getinfo
# check if "blocks" and "longestchain" number matches
./pirate z_getnewaddress
# example output: zs1zh96jj3qqdgrpkhnnuytpdm0lkqzcz9ed05r34phj3sr2n9v2xwenf7me83xgl9e8y9tk2n70yn
./zmigrate PIRATE zs1zh96jj3qqdgrpkhnnuytpdm0lkqzcz9ed05r34phj3sr2n9v2xwenf7me83xgl9e8y9tk2n70yn
# use your zs address there and wait for the process to finish. Scroll down in Agama Send tab to check operation statuses
```
### MacOS (OSX):
Open a terminal window and type the following one by one and use your Sapling address.
```
cd ~
wget https://github.com/PirateNetwork/komodo/releases/download/beta-0.3.1/komodo-zmigrate-beta-osx.zip
unzip komodo-zmigrate-beta-osx.zip
cd komodo-zmigrate-beta-osx
./pirate getinfo
# check if "blocks" and "longestchain" number matches
./pirate z_getnewaddress
# example output: zs1zh96jj3qqdgrpkhnnuytpdm0lkqzcz9ed05r34phj3sr2n9v2xwenf7me83xgl9e8y9tk2n70yn
./zmigrate PIRATE zs1zh96jj3qqdgrpkhnnuytpdm0lkqzcz9ed05r34phj3sr2n9v2xwenf7me83xgl9e8y9tk2n70yn
# use your zs address there and wait for the process to finish. Scroll down in Agama Send tab to check operation statuses
```
#### Windows guide [click here](https://github.com/PirateNetwork/docs/wiki/Use-zmigrate-Simple-UI-on-Windows)

## Use `zmigrate` dAPP
Make sure you are running Pirate native mode.
Generate a new sapling address with the following command
```
./pirate z_getnewaddress
```
This will return you a new address starting with **`zs`**. Example: `zs1zh96jj3qqdgrpkhnnuytpdm0lkqzcz9ed05r34phj3sr2n9v2xwenf7me83xgl9e8y9tk2n70yn`

Run the following command to start the `zmigrate` process.
```
./zmigrate PIRATE zs1zh96jj3qqdgrpkhnnuytpdm0lkqzcz9ed05r34phj3sr2n9v2xwenf7me83xgl9e8y9tk2n70yn
```
Change the address with your own sapling address.

Wait for the migrate process to finish, which can take few hours depending on the amount of `zutxos` in your wallet and your system hardware specification.

## How the `zmigrate` dApp works?
- Sends all funds from Sprout (`zc`) address to Sprout (`zc`) address first using `z_mergetoaddress` call (This will take most of the time as it is pure sprout transacton).
- After all funds moved to a new sprout address, the dApp starts sending them to unique new `R` addresses with a batch of 5000.0001 until there are enough to create a batch. Then, starting batching them up to 500.0001 until there is enough left for a batch. Then, it does 50.0001s batch as needed and one final. (This step may take some time as well as it does sprout transaction.)
- After all funds moved to new transparent addresses, it starts the final steps to move funds to Sapling (`zs`) addresses.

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
- Stop the Pirate wallet daemon
- [Backup the wallet.dat file](https://support.komodoplatform.com/en/support/solutions/articles/29000025198-how-to-backup-restore-komodo-or-assetchain-wallet-dat) first in a safe place then delete it from data dir
- Start the wallet again
- Import the sapling address(s)'s private key and start a fresh wallet

#### Export Sapling Addr Private Key
Enter the command below with your sapling address to get the private key.
```
./pirate z_exportkey zs1zh96jj3qqdgrpkhnnuytpdm0lkqzcz9ed05r34phj3sr2n9v2xwenf7me83xgl9e8y9tk2n70yn
```
You will get an output like below. This is your private key for the sapling z address.
```
secret-extended-key-main1qw3hr79rqgqqpqyh5dyplsjzm2cg8crykwpjr5j2pc0kle7tqkqanks33ar4nupcuxr0wvp58hzpazclgw2sg2e677augzdjmqj0supayuzuqmk3z5qqwgzmmygzh6up6alstzqneunwmdgnj5tanasqhxy7v620hnvw3fsdmmtnaysua6xdgmxg42j4xhjglqyp68yf76tceun767kw2x86ngfd4kdy559gu5gcz37uud84et4ppakrxl7he3ua4jg3kxz5tzfvjtswxgkgw
```
#### Import the sapling private key
Enter the following command in your terminal to import the key.
```
./pirate z_importkey secret-extended-key-main1qw3hr79rqgqqpqyh5dyplsjzm2cg8crykwpjr5j2pc0kle7tqkqanks33ar4nupcuxr0wvp58hzpazclgw2sg2e677augzdjmqj0supayuzuqmk3z5qqwgzmmygzh6up6alstzqneunwmdgnj5tanasqhxy7v620hnvw3fsdmmtnaysua6xdgmxg42j4xhjglqyp68yf76tceun767kw2x86ngfd4kdy559gu5gcz37uud84et4ppakrxl7he3ua4jg3kxz5tzfvjtswxgkgw
```