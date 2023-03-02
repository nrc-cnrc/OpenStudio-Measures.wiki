This repository contains measures and the files required to set up an OpenStudio-Server. The instructions below describes how to use this repo to run the server.

# Required software
1. [Docker Desktop](https://www.docker.com/products/docker-desktop/)
2. [Git](https://git-scm.com/downloads)

# Initial setup for OpenStudio-Server
1. Create a `.wslconfig` file according to [step 13](https://gitlabc.nrc-cnrc.gc.ca/IBP/openstudio-measures/-/blob/devel/install_Docker_WSL2.md)

2. Change the shared folder on the host machine to a location of your choice in the `env.sh` file [here](https://gitlabc.nrc-cnrc.gc.ca/IBP/openstudio-measures/-/blob/devel/env.sh#L67)




# Configuring the OpenStudio-Server
## Changing the fork of OpenStudio-Standards gem to be used
- You may set the exact fork of OpenStudio-Standards by changing the address [here](https://gitlabc.nrc-cnrc.gc.ca/IBP/openstudio-measures/-/blob/devel/env.sh#L128) and the branch to use, [here](https://gitlabc.nrc-cnrc.gc.ca/IBP/openstudio-measures/-/blob/devel/env.sh#L37)
## Setting the number of parallel simulations
- You may set the number of workers (# of simulations to run in parallel) [here](https://gitlabc.nrc-cnrc.gc.ca/IBP/openstudio-measures/-/blob/devel/env.sh#L62)
## Moving the server's VM image to another location
- run the following command to list all linux file systems

 `wsl -- list -v`
- shut them down

 `wsl --shutdown`
- check 

 `wsl --list -v`

- Export .tar file to the destination drive (create the folder at the destination first)

`wsl --export docker-desktop-data "<destination_drive>:\Docker\wsl\data\docker-desktop-data.tar" --unregister docker-desktop-data`
 
`wsl --import docker-desktop-data "<destination_drive>:\Docker\wsl\data"    "<destination_drive>:\Docker\wsl\data\docker-desktop-data.tar" --version 2`

