1. Disable your witness
   - `update_witness "username" "url" "SMK1111111111111111111111111111111114T1Anm" {} true`
   - Replace `username` and `url` with your information.
   - Copy and paste the command into the CLI_Wallet.
   - Wait for it to broadcast. You will see some yellow words scroll by and then a group of grayish-white text.
3. Close your wallet with `ctrl+d` if open.
4. Shut down smoked with `ctrl+c` (twice).
5. Make a copy of your smoke directory:
   - `cp -r ~/hotbox/smoke ~/smokebackup`
   - This is for redundancy in case we need it.
6. Remove the hotbox container
   - `docker rm hotbox`
8. `docker pull jrswab/hotbox`
8. `./run.sh`
   - To specify ports just add them to the end eg. `./run.sh 20001 28090`
   - If no ports are specified the script will expose port 2001 to 20001 and port 8090 to 28090.
   - If you have a firewall make sure to open the ports used.
11. `./smoked.sh`
12. `ctrl+b 1` to open the wallet window.
14. `./wallet.sh`
15. Unlock the wallet with your secret passphrase.
16. Re-enable your witness.
17. Re-lock your wallet (it seems smoked will run fine even if the wallet is locked and it's safer)