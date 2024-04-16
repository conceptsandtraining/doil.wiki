### Help

Each command for doil comes with its own help. If you struggle to use a command,
just add `-h` or `--help` to display the according help page. For example:
`doil instances:create --help`. Use a simple `doil` if you have no idea where to
start.

### Instances

An *instance* is one environment for an installation of ILIAS. The purpose of
**doil** is to make the management of these instances as simple as possible.
The following commands are available:

* `doil create` (alias for `doil instances:create`) creates a new instance in
  the current working directory
* `doil up <instance_name>` starts an instance that you have created before
* `doil path` prints the path to the location of the instance
* `doil ls` lists all available instances
* `doil login <instance_name>` logs you into the container running the instance
* `doil down <instance_name>` stops an instance to free the resources it needs
* `doil delete <instance_name>` deletes an instance you do not need anymore
* `doil status` lists the current running doil instances
* `doil exec <instance_name> <cmd>` executes a bash command inside the instance
* `doil csp <instance_name> -r <csp_rules>` add csp rules for one instance or for all instances with the -a flag

See `doil instances:<command> --help` for more information

### Repository

**doil** can use different ILIAS repositories to create instances. Per default,
the [repository of the ILIAS society](https://github.com/ILIAS-eLearning/ILIAS)
will be used to pull the ILIAS code. If you want to use another repository to get
the ILIAS code, you can use commands from `doil repo` to add and manage these
other repositories:

* `doil repo:add` will add a repository to the configuration
* `doil repo:update <repo_name>` will download the repo to **doil**'s local cache or update
  it if it is already downloaded
* `doil instances:create --repo REPO_NAME` will use the repo to create a new
   instance
* `doil repo:delete <repo_name>` - removes a repository
* `doil repo:list` - lists currently registered repositories

See `doil repo:<command> --help` for more information

### Global User Support

If you are running `doil` on a system with multiple users you can manage your
repositories and instances globally for all user. For that we implemented several
helper and flags.

#### Adding user to doil

The user who installed doil on the machine is already registered at doil. To add
another user simply use `doil system:user add <username>`. You can manage the users
with following commands:

* `doil user:add <username>` adds a user (needs sudo privileges)
* `doil user:delete <username>` deletes a user (needs sudo privileges)
* `doil user:list` lists the available users

See `doil user:<command> --help` for more information

#### The `--global` flag

Most commands in doil come with a `--global` flag. For instance if you created an
ILIAS instance with `doil create --global` the instance will then be available to
all registered users. You can start the instance with `doil up <instance> --global`.

If you want to create an instance with a global repository you have to use the flag
`-u|--use-global-repo`, e.g, `doil create -r ilias -u`

Following commands come with the `--global` flag:

**`doil instances`**
* `doil instances:create`
* `doil instances:up`
* `doil instances:down`
* `doil instances:delete`
* `doil instances:apply`
* `doil instances:path`
* `doil instances:login`
* `doil instances:exec`

**`doil repo`**
* `doil repo:add`
* `doil repo:delete`
* `doil repo:update`

**doil pack**
* `doil pack:import`
* `doil pack:export`

You can also create global instances with private repositories and vice versa.

### Pack

**doil** lets you transfer the data of one installation of ILIAS ot another. Instances
build with doil (instances from version >=1.1) are able to be exported.

* `doil pack:export` exports an instance
* `doil pack:import` imports an instance

See `doil pack:<command> --help` for more information

To start `doil:pack export` via cronjob you need two additional parameters. 
The first parameter (-T or --no-term) is attached to the **doil** commando. 
It ensures that docker can run without a terminal.
The second parameter (-c or --cron) is required for the `pack:export` command. 
It ensures that the console command does not open an additional terminal. 
The complete call then looks like this:

```bash
doil -T pack:export -c <instance_name> [-g]
```
### Quietmode and Logs

Most of the commands come with a `--quiet` flag to omit the log messages.
However, these logs are not lost, they are stored in `/var/log/doil/doil.log` and in `/var/log/doil/salt.log`. You may
want to add a rotation to this logfile.
