
## Components
Those components are the pillars of our solution. Each one tackles a different problem in the way of running a solution.

### Machine
Each developer can maintain only one machine at a time. That machine is based on Ubuntu 18.04 LTS by default, but a developer might change that later from the environment files. The default provisioned instance comes with 7.5 GB of RAM and 200 GB disk space to ensure smooth read/write operations over the network.

> Please note that each user can maintain a single machine only; creating a new machine will result in deleting the previous one.

### Devstack
Sultan can provision any devstack for you on the cloud. We are not requiring you to change the behavior of the devstack for this toolkit to work, and technically, we don't have to change Sultan if the infrastructure requirements in the devstack you're using have not changed. 

### Network
To ensure a secure environment and a reliable one, we implemented a firewall policy on all created instances this toolkit is creating. Those instances have an internal and external IP address. However, each developer's instance is only accessible by them, and nobody in the team nor on the internet is allowed to connect to any port on that instance.

The rules that ensure this behavior are:
```
DENY     0.0.0.0/0
ALLOW    <your.public.ip.address>
```

### SSH keys
For you to be able to access your instance and any private repo on Github, we ask for an SSH key to be available on your local machine during the deployment process. This key is expected to have access to your GCP space, and edx-platform Github repo. We are using GCP VMs to deploy your devstack on the cloud.  

Sultan is not carrying any keys between your machine and the remote machine. Instead, we use `AgentForwarding` to perform all necessary operations on the remote server. 

### Images
Images here are a helpful resource for you. Maintaining an up-to-date image will assist you to skip the deployment and the provisioning process. Launching a new instance will be doable in a few minutes with the help of images.

We have two types of images you can use:
1. The master image which is a clean image of the [devstack]() master branch.
    > Master images are prepopulated, you don't have to create one in order to use them. 
1. A user-specific image that a developer creates for themselves.
    > Each user is entitled to issuing/using only one user-specific-image; creating a new image of that type will result in deleting the previous one.
