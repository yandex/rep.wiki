NB for **Mac** users: before running the following commands, make sure you have VM with Docker running and DOCKER_* environment variables are set correctly by those commands: `boot2docker start && $(boot2docker shellinit)`

## Add custom modules

If you want to make custom modules available inside the container, 
 1. put those modules as directories into `$REPDIR/modules` or list them in `$REPDIR/modules/requirements.txt`. 
 2. Run `$REPDIR/install_modules.sh` afterwards

NB: `$REPDIR/install_modules.sh` is run inside `run.sh`

## Stopping container

`$REPDIR/stop.sh`

The state of the container will be preserved.

## Restarting container
after container has been stopped, you can restart with

`$REPDIR/run.sh`

## Removing container
Container can be removed only if it is stopped already.

`$REPDIR/remove.sh`

