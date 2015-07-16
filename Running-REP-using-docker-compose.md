To install REP it may take some time and courage since it depends on plenty of stuff. To get to your data analytics experience quickly we've loaded docker images with all the necessary packages, so you just need to pull and run them.

## Prerequisites:

1. install [Docker](http://docs.docker.com/installation/)
2. install [Docker-compose](http://docs.docker.com/compose/install/)
3. make sure no application is using port 8000 (can be changed)

4. boot2docker upgrade
5. boot2docker start
6. copy ...


## Steps:
1. checkout __scripts__ branch from the repo:

  `git clone -b scripts --single-branch https://github.com/yandex/rep.git` <br>
  **NB** `--single-branch` can save some traffic & time for download but it is not necessary, say, if you have git v1.7
2. Specify directory (__$BASEDIR__) that you'd like to use for running REP (it will store all the logs and notebooks): 

   ```
   export BASEDIR=~/instance01
   rep/docker-compose/init.sh $BASEDIR
   ```

3. Update configuration file: `docker-compose.yml` might need changing hostname (CERTHOSTNAME) and name of the image you want to use:
```
rep:
  image: anaderi/rep:latest
```
4. Run it:

  `cd $BASEDIR && ./run.sh`

Initial run may take a while (it downloads REP image).

5.1. (Linux) open <https://localhost:8000> in your browser, you will see the IPython dashboard (__NB__ mind HTTPS protocol!).

5.2. (Mac) you are running it on Mac (using boot2docker), instead of `localhost` use IP address provided by `boot2docker ip`

## First steps
To get started with the framework, look at the notebooks in /howto/

Notebooks in repository can be viewed (not executed) online at nbviewer:
http://nbviewer.ipython.org/github/yandex/rep/tree/master/howto/

There are basic introductory notebooks (about python, IPython) and more advanced ones (about the `REP` itself)

## Custom modules

If you want to make custom modules available to the IPython inside the container, put those modules as directories into `$BASEDIR/modules` or mention them in `$BASEDIR/modules/requirements.txt`.

## Stopping container

`cd $BASE_DIR ; docker-compose stop`

## Troubleshooting

Logs of starting container can be checked by `docker-compose logs` command, or IPython log is in `$BASEDIR/log/notebook.log`

Q: on MacOS X as I run `run.sh` I get errors like here https://github.com/docker/compose/issues/1694. 

A: to solve it:
```
# http://stackoverflow.com/questions/3987683/homebrew-install-specific-version-of-formula
# brew log 
# brew link --overwrite docker boot2docker
# brew unlink fig
cd /usr/local
git checkout 2e706af3ef6c8345c4dc02e4a7098cb141fcdafd Library/Formula/fig.rb
brew install fig
git checkout -- Library/Formula/fig.rb
cd
```

Q: as I `run.sh` I get
```
Get http:///var/run/docker.sock/v1.19/containers/json?all=1: dial unix /var/run/docker.sock: no such file or directory. Are you trying to connect to a TLS-enabled daemon without TLS?
Post http:///var/run/docker.sock/v1.19/containers/create: dial unix /var/run/docker.sock: no such file or directory. Are you trying to connect to a TLS-enabled daemon without TLS?
Error starting docker
```

A: make sure you have `docker`-server accessible by `docker` command. 