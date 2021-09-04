We need a service that automates the regression testing of RPC daemon in conjunction with Erigon, to be used to check the code before a release.

This service can be run on a machine (in the cloud perhaps) there there is an Erigon database (at least one copy), and where there is git and go compiler and other things required to pull in the code and build Erigon And RPC daemon.

On one hand, this service runs a gRPC server (first plain, for tests, then behind TLS, to ensure access control), which listens to the commands send by the CLI (command line interface) counterpart. One of the these commands is to test the code for specified branch or tag. Upon receiving such command, the QA server:

1. Checks out the specified code (`git checkout <branch or tag>`)
2. Builds Erigon (`make erigon`), RPC daemon (`make rpcdaemon`) And RPC test (`make rpctest`)
3. Restarts Erigon and RPC daemon: send SIGTERM signal, wait for some time for process to shut down, send SIGKILL signal if required), start the process again
4. Use `rpctest replay` command to run all the tests taken from the specified branch or tag of this repository: https://github.com/ledgerwatch/rpctests
5. Format the results of the tests as an HTML page and put it into a directory to be displayed by a web server (running on the same machine).
