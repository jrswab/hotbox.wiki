## Starting up a new witness
- A video walkthrough can be found on [bitchute](https://www.bitchute.com/video/7E6cl7p1uTmt/).
- The video and the walkthrough below assume you are using Ubuntu.
- If at anytime while using this guide, these instructions are unclear or you get stuck please message me on Discord.
- You can find be me in the [smoke.io Discord group](https://discord.gg/MpJH3qq) as "J. R. Swab".

### Pre-Hotbox Server Setup:
 - If you are on Windows, [download Putty](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html) to connect to your server.
 - MacOS and Linux users use your terminal.
#### As The Root User:
1. Change Root Password:
   - Trust no one. Even your hosting service.
   - Run: `passwd`
1. Update your server:
   - `apt-get update`
   - `apt-get upgrade`
1. Install a Firewall
   - `apt-get install ufw`
   - `ufw allow ssh`
   - `ufw allow 2001` - Smoked uses this port
   - `ufw allow 8090` - Smoked uses this port
   - `ufw deny http`
   - `ufw deny https`
   - `ufw default deny incoming`
   - `ufw default allow outgoing`
   - `ufw limit OpenSSH` - Helps prevent brute force attacks
   - `ufw enable`
2. Open a new terminal or putty session
3. Try to login again to make sure you are not locked out.
1. Create user (replace new_username with something else):
   - `# adduser new_username`
2. Add your new_username to the SUDO group:
   - `# usermod -a -G sudo new_username`
3. Create a password for the new user:
   - `# passwd new_user`
3. Set up Docker group and add your new user:
   - `sudo groupadd docker`
   - `sudo usermod -aG docker new_username`
4. Open a new terminal or putty session
5. Login with your new username and password.
   - If successful only use this user from now on.

#### As Your Created User:
1. Disable Root Login (optional but recomended):
   - `sudo nano /ect/ssh/sshd_config`
   - Change "PermitRootLogin" to no.
6. Update Your Shared Memory:
   - `sudo nano /etc/fstab`
   - At the bottom add: `tmpfs /run/shm tmpfs defaults,noexec,nosuid 0 0`
   - Save the file.
   - Reboot: `sudo reboot now`
1. Once the server is rebooted log back in as your created user.
1. Install Docker
   - [Use the official instructions from Docker](https://docs.docker.com/install/linux/docker-ce/ubuntu/)

### Installing the Hotbox:
!You need to run the following commands as the user you created above

!Do not run these as root or else the Hotbox will not have access to the files it needs
1. `cd`
1. `mkdir hotbox`
1. `wget https://github.com/jrswab/hotbox/releases/download/v2.0.5/run.sh`
1. `chmod 550 run.sh`
1. `docker pull jrswab/hotbox`
2. `./run.sh`
    - To specify ports just add them directly after run.sh eg. `./run.sh 20001 28090`
    - If no ports are specified the script will expose port 2001 to 20001 and port 8090 to 28090.
3. `./wallet.sh`
4. `set_password *PickPassphrase*`
5. `unlock <password set with set_password>`
5. `import_key *Your Smoke Private Active Key*`
6. `suggest_brain_key`
    - This will give you three keys. A private brain key (all words), a private WIF, and a Public WIF in that order from top to bottom.
    - Save these in a safe place. If you can I recommend encrypting them.
7. `import_key *Private WIF*`
    - Use the private WIF from the suggested brain key command above.
8. `ctrl+b` `c` to open a new Tmux window
9. `./config.sh`
    - Vim is also included in the Docker if you prefer that editor. Use `./config.sh vim`
10. Find the line that says `#witness =`
    - remove the `#` and add your Smoke username
    - eg. witness = "jrswab"
    - Quotes are required.
11. Find the line that says `#private-key =`
    - remove the # and add your private WIF we got from the wallet in step 10.
    - eg. `private-key = xxxxxxxxxxxxxxxx`
    - No quotes around the key.
12. Save and exit the config
    - In nano: ctrl + x then y to save the press enter to execute.
13. `./smoked.sh`
    - Now the witness is running. Wait until you see `handled block ] Got 1 transactions on block` showing on the screen. Once you see them you can now enable your witness.
14. `ctrl+b 0` to go back to the screen with your wallet.
15. `update_witness "username" "url" "Public Key" {} true`
    - Replace username and url with your information.
    - The "Public Key" is the public key we got from the wallet in step 10.
    - Copy and paste the command into the CLI_Wallet.
    - Wait for it to broadcast. You will see some yellow words scroll by and then a group of grayish-white text.

Now you can go back to the feed with `ctrl+b 1` to see the blocks!
Congrats! You are a witness now!