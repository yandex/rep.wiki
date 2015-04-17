# How to run REP using Docker

## Prerequisites:

1. install [Docker](http://docs.docker.com/installation/), make sure it is running
2. make sure no application is using port 8080 locally
3. create folders for running REP:
```
  mkdir REP ; cd REP
  mkdir logs
  mkdir notebooks
  mkdir ipykee
```


## Steps:
1. get Docker image of the container with REP:
`docker pull anaderi/rep`
2. make sure image is available locally (notice if `rep` is mentioned in the output of `docker images` command)
3. run REP within Docker container<br>
`sudo docker run -d -p 8080:8080 -p 8086:5000 -v $(pwd)/notebooks:/notebooks -v $(pwd)/log:/logdir -v $(pwd)/ipykee:/ipykee mikari/ipython-notebook-rep`
4.1 (Linux) open <http://localhost:8080> in your browser, you will see the dashboard with howto-s notebook.
4.2 (Mac) you are running it on Mac using boot2docker, instead of `localhost` use ip address provided by `boot2docker ip`

## First steps

To to get familiar with IPython, start from **00-abc-ipython.ipynb**, **00-intro_ipython.ipynb**.<br>
To understand how to work with ROOT: **00-intro-ROOT.ipynb**, **00-intro-ROOT_2.ipynb**.<br>
Working with classifiers is shown in: **02-howto-ToyMC-TMVA.ipynb**, **03-howto-ToyMC-Sklearn.ipynb**.<br>
To compare classifiers: **04-howto-ToyMC-Factory.ipynb**