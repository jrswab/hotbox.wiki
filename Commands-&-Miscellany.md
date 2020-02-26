## To detach from the Hotbox
1. `ctrl+b c` to open a new Tmux window (needed to detach).
2. `ctrl+h ` to detach the docker to the background of your server

## To enter the Hotbox
1. `./run.sh` (after typing this it may look like it hangs. Just press enter and you will see the docker prompt.)
2. If it looks like it hangs, if so just press enter to view the prompt

## Check if Hotbox is Running
* `docker container ps -a`.
* You should see something like:
  * `8753ea10189a jrswab/hotbox "/bin/bash" 22 minutes ago Up 22 minutes ...`
  * If you see the word "exited" your Hotbox is not running. To restart, run:
    * `docker rm hotbox`
    * `run.sh`