
**Before starting make sure that you have set up your [docker usergroup correctly](https://docs.docker.com/engine/install/linux-postinstall/)**

After you installed doil the basic system is ready to go. To get an instance of
ILIAS running you simply need to do following steps:

1. Head to a folder where you want to store your project. Usually `~/Projects`
1. Enter following command: `doil create -e ilias7 -r ilias -b release_7 -p 7.4 -u`

Don't worry, this will take a while. It creates and instance of ILIAS named `ilias7`
in your location from the repository `ilias` (see `doil repo:list`) with the known
branch `release_7` and the PHP version `7.4`.
Be aware, there is no check wich php version matches on which ILIAS version.

After this job is finished you can start your instance with `doil up ilias7` and head
to `http://doil/ilias7/` to see your fresh ILIAS installation.

You can also get a quick overview on running **doil** instances by navigating with your
browser to 'http://doil'. If you have changed the host variable in the doil.conf file you
have to call 'http://<host_value>'.

