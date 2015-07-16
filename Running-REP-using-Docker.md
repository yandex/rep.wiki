To install REP it may take some time and courage since it depends on plenty of stuff. To get to your data analytics experience quickly we've loaded docker images with all the necessary packages, so you just need to pull and run them.

## Prerequisites:

1. install [Docker](http://docs.docker.com/installation/), make sure it is running
2. make sure no application is using port 8080 (can be changed)

## Steps:
1. checkout __scripts__ branch from the repo:

  `git clone -b scripts --single-branch https://github.com/yandex/rep.git` <br>
  **NB** `--single-branch` can save some traffic & time for download but it is not necessary, say, if you have git v1.7
2. Specify directory (__$REPDIR__) that you'd like to use for running REP (it will store all the logs and notebooks): 

   ```
   export REPDIR=~/rep_container
   rep/docker/init.sh $REPDIR
   ```
3. Run it: 

  ```
  cd $REPDIR
  ./run.sh [--howto] [PORT_NUM]
  ```

Initial run may take a while (it downloads REP image). Specify `--howto` argument if you want to mount REP howtos, PORT_NUM - is port number you will use in the next step to connect to the ipython inside running docker container (default is 8080).

4.1. (Linux) open <http://localhost:8080> in your browser, you will see the dashboard with howto-s notebook.

4.2. (Mac) you are running it on Mac (using boot2docker), instead of `localhost` use IP address provided by `boot2docker ip`

## First steps
To get started with the framework, look at the notebooks in /howto/

Notebooks in repository can be viewed (not executed) online at nbviewer:
http://nbviewer.ipython.org/github/yandex/rep/tree/master/howto/

There are basic introductory notebooks (about python, IPython) and more advanced ones (about the `REP` itself)

## Custom modules

If you want to make custom modules available to the ipython inside the container, put those modules as directories into `$REPDIR/modules` or mention them in `$REPDIR/modules/requirements.txt`. Run `$REPDIR/install_modules.sh` right after starting the container.

## Stopping container

`$REPDIR/stop.sh`

## Troubleshooting

Diagnostics is saved in `$REPDIR/log/notebook.log` 