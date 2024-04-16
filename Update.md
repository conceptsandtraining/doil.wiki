If you use a **doil** version older than 20221110, we recommend completely removing an already installed
**doil** from the system. This includes already installed instances. Please have a look at [Removal-Tips](https://github.com/conceptsandtraining/doil/wiki/Removal-Tips) in this wiki. After that, you can proceed to the
Installation section.

Otherwise, use the update script.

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
* **update doil**
```bash
cd doil && sudo ./setup/update.sh
```
* **remove repo**
```bash
cd .. && rm -rf doil
```
* **run doil**
```bash
doil
