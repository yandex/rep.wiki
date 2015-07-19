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
2. Specify directory (__$INSTANCEDIR__) that you'd like to use for running instance of REP (it will contain all the logs and notebooks): 

  ```
   export INSTANCEDIR=~/instance01
   rep/docker/init.sh $INSTANCEDIR
  ```
3. Run it: 

  `cd $INSTANCEDIR && ./run.sh [PORT_NUM]`

  Initial run may take a while (it downloads REP image). Specify PORT_NUM to change listening port (default is 8080).

4. `open http://$(boot2docker ip):8080`

## First steps
To get started with the framework, look at the notebooks in /howto/

Notebooks in repository can be viewed (not executed) online at nbviewer:
http://nbviewer.ipython.org/github/yandex/rep/tree/master/howto/

There are basic introductory notebooks (about python, IPython) and more advanced ones (about the `REP` itself)

## Custom modules

If you want to make custom modules available to the ipython inside the container, put those modules as directories into `$INSTANCEDIR/modules` or mention them in `$INSTANCEDIR/modules/requirements.txt`. Run `$INSTANCEDIR/install_modules.sh` right after starting the container.

## Stopping container

`$INSTANCEDIR/stop.sh`

## Removing container

`$INSTANCEDIR/remove.sh`

## Troubleshooting

Diagnostics is saved in `$INSTANCEDIR/log/notebook.log` 