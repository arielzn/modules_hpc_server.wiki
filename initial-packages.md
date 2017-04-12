# Initial packages installation

## From official repositories

    sudo apt-get install build-essential vim emacs

## Custom repos

### R project

Add to /etc/apt/sources.list

`deb https://cran.rediris.es/bin/linux/ubuntu trusty/`

Get the packager keys and update repo list:

    gpg --keyserver keyserver.ubuntu.com --recv-key E084DAB9
    gpg -a --export E084DAB9 | sudo apt-key add - 
    sudo apt-key update
    sudo apt-get update

Install the base package and any other you wish:

    sudo apt-get install r-base



