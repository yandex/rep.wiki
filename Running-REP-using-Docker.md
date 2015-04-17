To install REP it may take some time and courage since it depends on plenty of stuff. To get to your data analytics experience quickly we've loaded docker images with all the necessary packages, so you just need to pull and run them.

## Prerequisites:

1. install [Docker](http://docs.docker.com/installation/), make sure it is running
2. make sure no application is using port 8080 (can be changed)

## Steps:
1. checkout __scripts__ branch
`git checkout scripts`
2. Specify which directory (__$BASEDIR__) you'd like to use for running REP: 
`docker/init.sh $BASEDIR`
3. Run it: `cd $BASEDIR && ./run.sh --howto [PORT_NUM]`
Initial run may take some time until it downloads REP images. Omit `--howto` argument if you don't need to mount howtos.
4. (Linux) open <http://localhost:8080> in your browser, you will see the dashboard with howto-s notebook.
5. (Mac) you are running it on Mac (using boot2docker), instead of `localhost` use IP address provided by `boot2docker ip`

## First steps

To to get familiar with IPython, start from **00-abc-ipython.ipynb**, **00-intro_ipython.ipynb**.<br>
To understand how to work with ROOT: **00-intro-ROOT.ipynb**, **00-intro-ROOT_2.ipynb**.<br>
Working with classifiers is shown in: **02-howto-ToyMC-TMVA.ipynb**, **03-howto-ToyMC-Sklearn.ipynb**.<br>
To compare classifiers: **04-howto-ToyMC-Factory.ipynb**