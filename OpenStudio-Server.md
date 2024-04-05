# Setting up OpenStudio Server
Basic instructions can be found in the server script folder's [README.md](https://github.com/nrc-cnrc/OpenStudio-Measures/tree/main/openstudio-server#readme). 


# Configuring OpenStudio Server
Basic configurations are described [here](https://github.com/nrc-cnrc/OpenStudio-Measures/tree/main/openstudio-server#readme). The following are advanced settings sometimes needed to accommodate development or testing of this repository or openstudio-standards.
 - Edit the env.sh file as required:
   - Define the shared folder for output files. This folder is typically located in a larger and slower drive than the one hosting docker (we use it to shift files out of the docker virtual drive). Set value of `docker_win_root`.
   - Alter reference version of OpenStudio. Set value of `os_version`.
   - Alter number of worker nodes on the server. This sets the number of simulations that will be run in parallel by PAT and has sensible defaults. See `workers`.
   - Change the branch of openstudio-standards by altering the following e.g. replace `nrcan-nrc` to another branch e.g. `nrcan`
```
server_gems+=("openstudio-standards" "openstudio-standards" "nrcan_nrc")
```
# Deploying OpenStudio Server

Basic instructions for deploying the server can be found in this [README.md](https://github.com/nrc-cnrc/OpenStudio-Measures/tree/main/openstudio-server#readme).