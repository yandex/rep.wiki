## REPDIR contents

### Scripts

* `run.sh` -- start the container (or re-start if it was stopped previously)
* `stop.sh` -- stop the running container
* `remove.sh` -- remove the container
* `exec.sh` -- executes a command within running container, if no arguments given, then simply launches `bash` inside of it
* `install_modules.sh` -- install modules referenced or located in `modules` dir (see below). it is executed upon start of the container

### Folders

* `etc` -- mounted to `/etc_docker` within container, may contain useful settings/scripts to pass within
* `logs` -- ipython logs, mounted to `/logs` within container
* `notebooks` -- either directory or link to directory with your notebooks, mounted to `/notebooks` within container
* `modules` -- modules or `requirements.txt` that can be installed, mounted to `/python_modules` within container
* `ipykee` -- repository for keeping tracks of your project, mounted to `/ipykee` within container

### Other

if you use `docker-compose`, then you will also have `docker-compose.yml` in the REPDIR, that contains configuration of containers you are running with `run.sh`