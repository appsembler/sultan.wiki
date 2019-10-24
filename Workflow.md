Before jumping into Let's Start section, we strongly feel you understand the workflow this toolkit is implementing and how to work with that flow to gain the most out of it.
1. You will start from within your machine. First, we need to clone the repo and create  a copy of the `.env` file using `make environment.create`.
    ```shell
    $ git clone git@github.com:appsembler/sultan.git
    $ cd sultan
    $ make environment.create
    ```
1. You will start from within your machine. Please make sure you have access to [appsembler-devstack-30](https://console.cloud.google.com/compute/instances?project=appsembler-devstack-30&authuser=1&folder&organizationId&supportedpurview=project&instancessize=50) project in GCP.
1. Make sure to override the key flags in your newly created `.env.<username>` file.  Here are the most important values to override:
    - `SSH_KEY`: The path to your SSH key that has access to GCP and Github. Access to Github is only required if you're cloning a private repository or pushing to a protected project.
    - `PROJECT_ID`: The ID of the GCP project that is going to host your devstack.
    - `SERVICE_ACCOUNT_EMAIL`: This is the GCP project's service account email address. Usually, Google will give you this email during project creation or cab be granted to you by the project admin.
    - `SERVICE_KEY_PATH`: The path to the downloaded JSON file key of your GCP project.
1. Sultan has playbooks that help you getting your remote machine ready.
1. After deploying the machine, we automatically provision the devstack for you. This will be performed right after the deployment is successfully done.
1. After provisioning the devstack, you can create an image of your instance to help you skip steps 4 and 5 in the future.
1. To work on the devstack, you need to mount the remote workspace on your machine. Sultan will help you do so without worrying about the technicalities.
1. During the development, you can run any command against the remote machine or against the devstack using the Sultan's `make` targets.
1. After finishing, you can just unmount the volumes and stop the servers.

Picking up from where you left is super easy using this approach; changes will be reflected immediately on the machine, and your computer is going to remain clean if you used the communicated with your instance using Sultan's `make` targets and didn't manually play with the infrastructure.
