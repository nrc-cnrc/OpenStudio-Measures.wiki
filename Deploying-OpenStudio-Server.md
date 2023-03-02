**Please complete the [initial set up](https://github.com/nrc-cnrc/OpenStudio-Measures/wiki/Set-up-and-configure-the-OpenStudio-Server) for the OpenStudio-Server, prior to following the steps below**

1. Start Docker Desktop
2. Open a git bash terminal at this [directory](https://github.com/nrc-cnrc/OpenStudio-Measures/tree/main/openstudio-server) and run the command:

`./1-configure-start-server.sh`

The server will start the containers to download the gems and dependencies and set up the server.

3. To stop the server, run 

`./2-stop-server.sh`

4. Run the following command to shuwdown the virtual machine (otherwise it will continue to take up RAM)

`wsl --shutdown`
