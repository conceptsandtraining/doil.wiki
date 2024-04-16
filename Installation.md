**Doil** comes with some dependencies that must be fulfilled before installation. Please have a look at the [Dependencies](https://github.com/conceptsandtraining/doil/wiki/Dependencies) page in this wiki.  
In addition, the installation of **doil** will fail if artifacts from a previously installed **doil** version are still present. To prevent this, the uninstall script can be called before installation. Please have a look at the [Uninstall](https://github.com/conceptsandtraining/doil/wiki/Uninstall) page.

Please follow these steps to install **doil**:  

* **download and unpack the [latest release](https://github.com/conceptsandtraining/doil/releases)**
```bash
mkdir doil | curl -L $(curl -s https://api.github.com/repos/conceptsandtraining/doil/releases/latest | grep tarball_url | cut -d "\"" -f4) | tar xz -C doil --strip-components=1
```
* **adjust the settings in `doil/setup/conf/doil.conf` to your needs**
  - host - set this if to your hostname if you use doil on a remote host
  - mail_password - change this for a more secure password
  - global_instances_path - **doil** will install all global instances to this path. Attention, paths with 'home' are not allowed here.
```bash
nano doil/setup/conf/doil.conf
```
* **install doil**
```bash
cd doil && sudo ./setup/install.sh
```
* **remove repo**
```bash
cd .. && rm -rf doil
```
* **run doil**
```bash
doil
```