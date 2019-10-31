### Requirements
1. A UNIX-based machine (Ubuntu or OsX).
1. Python 3 bin in your `$PATH`.
1. [Authenticated GCloud](https://cloud.google.com/sdk/gcloud/reference/auth/login).
1. [SSHFS](https://osxfuse.github.io).              _(Optional)_
1. [FUSE](https://osxfuse.github.io) for macOS.     _(Optional)_
1. A reliable internet connection (For better communication).

### Setting up the environment
#### Before you start
- Please refer to the [Components](https://github.com/appsembler/sultan/wiki/components) fore more info on how to install and configure GCloud.
- You need `virtualenv` library on your machine for our Makefile to execute commands. You can install it using `sudo pip install virtualenv`
- After installing GCloud, you need to source `~/.bash_profile` or `~/.zshrc` which ever one is used to make gcloud binary active in the `$PATH`

#### Local configurations

- To edit the default values in `.configs` file, you can create a personal copy of the `.configs` file using
    ```bash
    $ make environment.create
    ```

> NOTE: Make sure to un-comment the variables you override in `.configs.<username>` file. Run `make environment.debug` to make sure your overrides took effect.

- In the created file, there are plenty of environment variables that you can override. For example, if you have a specific `SSH_KEY` linked to your Github and your GCP space you can customize it using
    ```bash
    SSH_KEY="$(HOME)/.ssh/appsembler"
    ```
- And also, there are some environment variables that we'd rather you not to change and those are usually marked with `DON'T CHANGE` tag.

- You can check the final values of those environment variables to be used in Makefile by running
    ```bash
    $ make environment.display
    ```

#### Remote machine setup
Start by setting up the instance, the firewall rules, the local configurations, and provisioning your devstack
```bash
$ make instance.setup
```

Now we can assume that your devstack is running and accessible from you. To verify that, you can run the following commands
```bash
$ make instance.ping
$ curl -I edx.devstack.lms:18010
```

The first command is to verify that you can access the server. If it fails, there's probably an error with your Firewall configurations. The second command is more about verifying that the devstack is actually running inside your server, and that you are able to access that devstack. If the second command fails, there's probably an error with your devstack or it might not be running at all.

#### Running the devstack

After finishing the above you can run the devstack from your local machine using the following command
```bash
$ make devstack.run
```

#### Mounting the work directory
Mounting the work directory on your machine will allow you to start the development process on cloud. You can do the mounting using:
```bash
$ make devstack.mount
```

After finishing you can unmount using 
```bash
$ make devstack.unmount
```
Note that `unmount` target will stop the server as well.


### Create an image
After provisioning your instance you can create an image from your server immediately so that you don't have to repeat steps 1 to 5.

> The following commands will stop your instance if it's running and will remove any previous image if it exists.

- To create a master image:
    ```bash
    $ make image.master.create
    ```

    > Master images are meant to be shipped from a clean, stable instance provisioned from the [devstack](https://www.github.com/appsembler/devstack) master branch. Please don't issue ones from a dirty instance. 

- To create a specific image for yourself:
    ```bash
    $ make image.create
    ```

### Create an instance from an image
- To create an instance from the master image:
    ```bash
    $ make instance.setup.image.master
    ```

- To create an instance from a previously exported user-specific image run
    ```bash
    $ make instance.setup.image
    ```
    This command will remove the previously created instance if exists before checking the image. If you don't have an already exported image and you run this command you'll end up losing your instance for nothing.

### Reconnecting to instance after your IP changes
If your machine disconnected from the network and reconnected again, then most probably you'll end up with a different IP address that the firewall won't recognize. To overcome this issue all you have to do is:
```bash
$ make instance.restrict
```
This command is probably one of the most used commands in this toolkit as it is your gateway to interact with the server. 

### The hosts file
Usually, devstack developers are [asked](https://github.com/appsembler/devstack/#add-etchosts-entries) to modify their own `/etc/hosts` file in their system to match their docker host IP. We automatically manage this process now every time you start and stop a devstack instance.

The command that's responsible of updating your hosts file runs an Ansible script against your local machine so that it keeps track of the changes it performs there. We will revert the changes as soon as you `stop` your cloud instance.

### Start and stop the devstack
You can start the devstack without having to SSH into the server using
```bash
$ make devstack.run
```

> Note that you can hit `ctrl + c` anytime after the target finishes running the frontend server. 

To stop the devstack servers properly you can run:
 ```bash
$ make devstack.stop
```
