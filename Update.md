If you use a **doil** version older than 20221110, we recommend completely removing an already installed
**doil** from the system. This includes already installed instances. After that, you can proceed to the
Installation section.

Removal Tips:

* `docker ps -a` shows all containers
* `docker rm <container_id>` removes container by id (ensure to delete all doil instances)
* `docker images` shows all images
* `docker rmi <image_id>` remove image by id (ensure to delete all doil images)
* `docker volume ls` shows all volumes
* `docker volume rm <volume_name>` remove volume by name (ensure to delete mail, proxy and salt)
* `docker network prune` removes all networks without dependencies
* `sudo rm -rf /etc/doil /usr/local/lib/doil /usr/local/share/doil /usr/local/bin/doil ~/.doil /var/log/doil`
* remove the instances folders or if you placed all instances in one folder remove the whole folder

Otherwise, use the update script.

1. checkout the newest master branch or copy and extract the zip
2. cd into the unpacked directory
3. if you run global instances make sure to adjust 'global_instances_path' in `setup/conf/doil.conf` to specify 
where to place them, default is '/srv/instances'. Attention, paths with 'home' are not allowed here. The update
will move all global instances to the set path.
4. execute sudo ./setup/update.sh in order to update **doil**
5. you can remove the downloaded folder afterward