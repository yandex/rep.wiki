To install REP it may take some time and courage since it depends on plenty of stuff. To get to your data analytics experience quickly we've loaded docker images with all the necessary packages, so you just need to pull and run them.

## Prerequisites:

1. install [Docker](http://docs.docker.com/installation/), make sure it is running
2. make sure no application is using port 8080 (can be changed)

## Steps:
1. Clone & checkout __scripts__ branch

  `git clone -b scripts --single-branch https://github.com/yandex/rep.git`
2. Specify which directory (__$BASEDIR__) you'd like to use for running REP: 

  `cd rep/docker && ./init.sh $BASEDIR`
3. Run it: 

  `cd $BASEDIR && ./run.sh --howto [PORT_NUM]`
Initial run may take a while (it downloads REP image). Omit `--howto` argument if you don't need to mount howtos.

4.1. (Linux) open <http://localhost:8080> in your browser, you will see the dashboard with howto-s notebook.

4.2. (Mac) you are running it on Mac (using boot2docker), instead of `localhost` use IP address provided by `boot2docker ip`

## First steps
To get started with the framework, look at the notebooks in /howto/

Notebooks in repository can be viewed (not executed) online at nbviewer:
http://nbviewer.ipython.org/github/yandex/rep/tree/master/howto/

There are basic introductory notebooks (about python, IPython) and more advanced ones (about the `REP` itself)