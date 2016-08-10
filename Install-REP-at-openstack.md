# How to install REP at openstack 

1. create instance with at least 2GB of RAM (the more the better). Use one of the modern images (Ubuntu 14+ or CentOS 7+ or CoreOS). (e.g. named `lhcb-pid.cern.ch`)
2. login to the instance, [install Docker](https://docs.docker.com/engine/installation/centos/), 
3. start docker daemon (`service docker start`), make sure it runs, e.g. by `docker version` command
4. clone REP repository `git clone https://github.com/yandex/rep.git --depth 1`
5. create environment file that would specify configuration of docker container, e.g.:

  ```
  cat << EOF > ~/rep/env.sh
  SHELL=/bin/bash
  PASSWORD="#####"
  GENERATE_SSL_HOSTNAME=lhcb-pid.cern.ch
  EOF
  ```

  `PASSWORD` - used for HTTP authorization
  `GENERATE_SSL_HOSTNAME` - hostname to generate SSL certificate for

5. change to `~/rep` directory and run `make -e ENV=env.sh -e PORT=443 run-daemon`
6. open https://lhcb-pid.cern.ch in your browser

## Tuning

  * Notebooks by default would be stored at ~/rep/notebooks folder. if you want to override it, just define `NOTEBOOKS` environment variable or pass it as `-e NOTEBOOKS=/my/notebooks/folder` argument of `make`


## Troubleshooting

if you cannot access any host besides localhost, most likely you have to specify CERN DNS by adding `--dns 137.138.17.5` to docker start options. e.g. for CentOS7 it should be specified in `/etc/systemd/system/multi-user.target.wants/docker.service` file.
