This repository contains measures and the files required to set up an OpenStudio-Server. The instructions below describes how to use this repo to run the server.

# Required software
1. [Docker Desktop](https://www.docker.com/products/docker-desktop/)
2. [Git](https://git-scm.com/downloads)

# Initial setup for OpenStudio-Server
1. Create a `.wslconfig` file according to [step 13](https://github.com/nrc-cnrc/OpenStudio-Measures/blob/main/install_Docker_WSL2.md)

2. Change the shared folder on the host machine to a location of your choice in the `env.sh` file [here](https://github.com/nrc-cnrc/OpenStudio-Measures/blob/main/env.sh#L67)




# Configuring the OpenStudio-Server (OPTIONAL)
**If you're unsure if you need to change any of these settings, it's best to leave them at their default settings**
### Changing the fork or branch of the OpenStudio-Standards gem to be used

- Set the exact fork of OpenStudio-Standards by changing the address [here](https://github.com/nrc-cnrc/OpenStudio-Measures/blob/main/env.sh#L128) and the branch to use, [here](https://github.com/nrc-cnrc/OpenStudio-Measures/blob/main/env.sh#L37)
### Setting the number of parallel simulations
- Set the number of workers (# of simulations to run in parallel) [here](https://github.com/nrc-cnrc/OpenStudio-Measures/blob/main/env.sh#L49)
### Moving the server's VM image to another location
- run the following command to list all linux file systems

 `wsl -- list -v`
- shut them down

 `wsl --shutdown`
- check 

 `wsl --list -v`

- Export .tar file to the destination drive (create the folder at the destination first)

`wsl --export docker-desktop-data "<destination_drive>:\Docker\wsl\data\docker-desktop-data.tar" --unregister docker-desktop-data`
 
`wsl --import docker-desktop-data "<destination_drive>:\Docker\wsl\data"    "<destination_drive>:\Docker\wsl\data\docker-desktop-data.tar" --version 2`

