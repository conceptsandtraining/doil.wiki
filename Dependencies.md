
**doil** tries to use as little 3rd party software on the host system as possible,
however **doil** needs [Docker](https://www.docker.com/) in order to work:

* docker (follow [this](https://docs.docker.com/engine/install/) instructions depending on your os to install docker), if you have installed docker by your package manager ensure that **docker-buildx-plugin** and **docker-compose-plugin** are available and installed and also executable by your user.
* make sure that you have set up your [docker usergroup](https://docs.docker.com/engine/install/linux-postinstall/) correctly
* git
* .ssh folder in your home directory. **doil** will mount it into the container. **doil** needs this to give you access to your private git repositories that may be used. 

Additional dependencies, but these are installed automatically inside a container during setup.

* php version => 7.4
* php*.*-zip
* php*.*-dom
* composer version = depending on installed php version
* symfony/console
* symfony/filesystem
* symfony/process
* pimple
* ext/posix
* ext/zip
* ext-openssl
* psr/log
* monolog/monolog

The easiest way to fulfill the dependencies is Ubuntu 22.01, but it should also be possible with any other Linux installation.