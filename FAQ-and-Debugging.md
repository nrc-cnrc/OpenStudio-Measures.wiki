# FAQ

### Datapoint failures on OpenStudio-Server
1. [My simulation run ends up getting a 'Killed' error message on my server, what could be the problem?](#my-simulation-run-ends-up-getting-killed-on-my-server-what-could-be-the-problem)


# Datapoint failures on OpenStudio-Server
##### My simulation run ends up getting a 'Killed' error message on my server, what could be the problem?
   - Answer: This is likely done by the kernel. The kernel might stop a process if it's running out of disk space or RAM when a reporting measure is run. Keep an eye on your machine's RAM as simulations run; if it hits 100% usage and then it fails, then it's likely the cause.
   - Solutions:
      - Increase RAM allowance for the server
      - Optimize the measure
      - Limit the number of worker nodes (smaller number of simultaneous simulations means less RAM is needed)
   