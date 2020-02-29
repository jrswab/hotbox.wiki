1. Disable your witness
    * `update_witness "username" "url" "SMK1111111111111111111111111111111114T1Anm" {} true`
    * Replace `username` and `url` with your information.
    * Copy and paste the command into the CLI_Wallet.
    * Wait for it to broadcast. You will see some yellow words scroll by and then a group of grayish-white text.
2. Close your wallet with `ctrl+d` if open.
3. Shut down smoked with `ctrl+c`.
4. Make a copy of your smoke directory:
   - `cp -r smoke ~/smokebackup`
5. [Download the latest release of setup.sh](https://github.com/jrswab/hotbox/releases)
   - `wget https://github.com/jrswab/hotbox/releases/download/v2.2.0/setup.sh`
   - Change `v2.2.0` to the most recent version as listed on the releases page.
6. Run the script `sh setup.sh`
7. Once completed; logout and log in as the new user you created during the setup.
8. Open the Hotbox directory: `cd hotbox`
9. `./run.sh`
    * To specify ports just add them to the end eg. `./run.sh 20001 28090`
    * If no ports are specified the script will expose port 2001 to 20001 and port 8090 to 28090.
10. Leave the Hotbox `ctrl+c` (twice)
11. Remove the docker instance
   - `docker rm hotbox`
12. Delete the created smoke directory
   - `rm -rf smoke`
   - !Make sure you are in the Hotbox directory we created before running this command!
13. Copy your backed up smoke directory to it's new location
   - `cp ~/smokebackup ~/hotbox/smoke`
14. `./run.sh`
15. `./smoked.sh` and wait for your witness to catch up with the chain.
16. `ctrl+b 1` to change to the wallet window.
17. `./wallet.sh`
18. Unlock the wallet with your secret passphrase.
19. Re-enable your witness.
20. Lock your wallet (smoked will run fine even if the wallet is locked and it's safer)

To get back to the smoked screen to see the blocks fall into place type `ctrl+b 0`.