1. Login to your new server; the host should provide you with root access details.
2. [Download the latest release of setup.sh](https://github.com/jrswab/hotbox/releases)
3. Run the script `sh setup.sh`
4. Once completed; logout and log in as the new user you created during the setup.
5. Open the Hotbox directory: `cd hotbox`
6. `sh run.sh`
7. You will be asked `Do you wish to run an RPC node?`
  - Type `y` (lowercase)

That's all there is to it!
If you are on a home or office network and not a VPS make sure you use port forwarding to `2001` and `8090`