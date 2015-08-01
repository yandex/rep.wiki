To install REP it may take some time and courage since it depends on plenty of stuff. To get to your data analytics experience quickly we've loaded docker images with all the necessary packages, so you just need to pull and run them.

## Prerequisites:

0. Install [VirtualBox](https://www.virtualbox.org)
1. install [Docker](http://docs.docker.com/installation/), make sure it is running

  ```
brew install docker
brew install boot2docker
boot2docker init
boot2docker start
$(boot2docker shellinit)
  ```
2. make sure no application is using port 8080 (default port can be changed)

## Steps:
1. checkout __scripts__ branch from the repo:

  `git clone -b scripts --single-branch https://github.com/yandex/rep.git` <br>
  **NB** `--single-branch` can save some traffic & time for download but it is not necessary, say, if you have git v1.7
2. Specify your [REP instance directory](https://github.com/yandex/rep/wiki/REPDIR) (__$REPDIR__) that you'd like to use for running REP (it will contain scripts, logs and your notebooks (or links to it): 

  ```
   export REPDIR=~/instance01
   rep/docker/init.sh $REPDIR
  ```
3. Run it: 

  `cd $REPDIR && ./run.sh [PORT_NUM]`

  Initial run may take a while (it downloads REP image). Specify PORT_NUM to change listening port (default is 8080).

4. `open http://$(boot2docker ip):8080`

See [container maintenance](https://github.com/yandex/rep/wiki/Docker-container-maintenance) for further details on managing container.

## Troubleshooting

Diagnostics is saved in `$REPDIR/log/notebook.log` 