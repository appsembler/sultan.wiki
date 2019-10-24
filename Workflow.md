Before jumping into Let's Start section, we strongly feel you understand the workflow this toolkit is implementing and how to work with that flow to gain the most out of it.

1. You will start from within your machine. Please make sure you have access to [appsembler-devstack-30](https://console.cloud.google.com/compute/instances?project=appsembler-devstack-30&authuser=1&folder&organizationId&supportedpurview=project&instancessize=50) project in GCP.
1. In the beginning, no machines are assigned to you. The toolkit will help you creating a new machine with the specifications, and the access rules mentioned above.
1. The utility has playbooks that will help you prepare your machine, the host of the devstack.
1. After deploying the machine, you will need to provision the devstack. This will be performed automatically after the deployment is successfully done. 
1. After provisioning the devstack, you can create an image of your instance to help you skip steps 3 and 4.
1. To work on the devstack, you need to mount the volumes on your machine. The toolkit will help you do so without worrying about the technicalities.
1. during the development, you can run any command on the instance or in the devstack using the Make targets.
1. After finishing, you can just unmount the volumes and stop the servers.

Picking up from where you left is super easy using this approach, changes will be reflected instantly on the machine, and your computer is surely going to remain clean if you used the Make targets and didn't manually play with the infrastructure.
