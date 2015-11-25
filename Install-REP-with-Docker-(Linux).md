To install REP it may take some time and courage since it depends on plenty of stuff. To get to your data analytics experience quickly we've loaded docker images with all the necessary packages, so you just need to pull and run them.

## Prerequisites:

1. install [Docker](http://docs.docker.com/installation/), 
2. make sure `docker` daemon is running (`sudo service docker start`)
3. make sure no application is using port 8888 (this is the default port that can be changed): (most likely `netstat -anl|grep 8888` should return empty result)

## Steps:

    git clone https://github.com/yandex/rep.git
    cd rep
    [sudo] make run
    
open <http://localhost:8888> in your browser (or use server_IP instead of localhost), you will see Jupyter dashboard with `rep-howto` directory there.

  **NB**: if you don't like using `sudo`, just add yourself to `docker` (or `dockerroot` - depending on your Linux distribution) group (e.g. ```usermod -G docker `whoami` ```)
   
## A bit of tuning (waiting for [PR #51](https://github.com/yandex/rep/pull/51) acceptance)

If you’d like to use your local folder with notebooks with REP, you can specify it by passing path to it to `NOTEBOOKS` variable of `make`, e.g.

    make -e NOTEBOOKS=~/notebooks run


## Troubleshooting

Diagnostics is saved in `/notebooks/jupyter.log`