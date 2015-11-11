To install REP it may take some time and courage since it depends on plenty of stuff. To get to your data analytics experience quickly we've loaded docker images with all the necessary packages, so you just need to pull and run them.

## Prerequisites:

Install [docker toolbox](https://www.docker.com/docker-toolbox)

## Steps (Kitematic):

1. Run [Kitematic](https://www.docker.com/docker-kitematic), which is part of docker toolbox
2. Press ‘+New’ button
3. find ‘yandex/rep’ image in the list
4. press ‘Create’ button
5. as soon as it downloads and starts you can open Jupyter interface by clicking on ‘Settings -> Ports’ and going to IP:Port mentioned there. 


## Console-based alternative

if you would like as soon as you have installed docker toolbox, you can start it from console:

    docker-machine start default # starting VM
    docker pull yandex/rep:latest
    git pull https://github.com/yandex/rep.git
    cd rep
    make run # for REP interactive start or
    make run-daemon # to run REP in the background

## Troubleshooting

Diagnostics is saved in `jupyter.log` in the root folder shown by Jupyter or you can look it by `make logs` command