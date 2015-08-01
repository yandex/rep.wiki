To install REP it may take some time and courage since it depends on plenty of stuff. To get to your data analytics experience quickly we've loaded docker images with all the necessary packages, so you just need to pull and run them.

## Prerequisites:

1. install [Docker](http://docs.docker.com/installation/), 
2. make sure `docker` daemon is running (`sudo service docker start`)
3. make sure no application is using port 8080 (this is the default port that can be changed): (most likely `netstat -anl|grep 8080` should return empty result)

## Steps:
1. checkout __scripts__ branch from the repo:

  `git clone -b scripts --single-branch https://github.com/yandex/rep.git` <br>

  **NB** `--single-branch` can save some traffic & time for download but it is not necessary, say, if you have git v1.7
2. Specify your [REP instance directory](https://github.com/yandex/rep/wiki/REPDIR) (__$REPDIR__) that you'd like to use for running REP (it will contain scripts, logs and your notebooks (or links to it): 

   ```
   export REPDIR=~/instance_rep
   rep/docker/init.sh $REPDIR
   ```
3. Run the container: 

  ```
  sudo $REPDIR/run.sh [PORT_NUM]
  ```

  Initial run may take a while (it downloads REP image). Specify PORT_NUM if you want to change default port number (8080) to connect to the IPython inside docker container.
  **NB**: if you don't like using `sudo`, just add yourself to `docker` (or `dockerroot` - depending on your Linux distribution) group (e.g. ```usermod -G docker `whoami` ```)

4. open <http://localhost:8080> in your browser (or use server_IP instead of localhost), you will see IPython dashboard `howto` directory.

See [container maintenance](https://github.com/yandex/rep/wiki/Docker-container-maintenance) for further details on managing container.

## Troubleshooting

Diagnostics is saved in `$REPDIR/log/notebook.log`