To install REP it may take some time and courage since it depends on plenty of stuff. To get to your data analytics experience quickly we've loaded docker images with all the necessary packages, so you just need to pull and run them.

## Prerequisites:

1. install [Docker](http://docs.docker.com/installation/)
2. install [Docker-compose](http://docs.docker.com/compose/install/)
3. make sure no application is using port 8080 (port can be changed)

## Steps:
1. checkout __scripts__ branch from the repo:

  `git clone -b scripts --single-branch https://github.com/yandex/rep.git` <br>
  **NB** `--single-branch` can save some traffic & time for download but it is not necessary, say, if you have git v1.7
2. Specify directory (__$REPDIR__) that you'd like to use for running REP (it will store all the logs and notebooks): 

   ```
   export REPDIR=~/instance01
   rep/docker-compose/init.sh $REPDIR
   ```

3. Update configuration file: `docker-compose.yml` might need changing hostname (CERTHOSTNAME) and name of the image you want to use:
```
rep:
  image: anaderi/rep:latest
```
4. Run it:

  `cd $REPDIR && ./run.sh`

Initial run may take a while (it downloads REP image).

5. open <https://localhost:8080> in your browser, you will see the IPython dashboard (__NB__ mind HTTPS protocol!).

## Custom modules

If you want to make custom modules available to the IPython inside the container, put those modules as directories into `$REPDIR/modules` or mention them in `$REPDIR/modules/requirements.txt` and run `$REPDIR/install_modules.sh`

## Troubleshooting

Logs of starting container can be checked by `docker-compose logs` command, or IPython log is in `$REPDIR/log/notebook.log`
