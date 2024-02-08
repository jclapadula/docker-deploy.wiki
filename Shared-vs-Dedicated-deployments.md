In Shared deployments you share a VM with other users and you have to specify limits (CPU and Memory) for each of your services.

In Dedicated deployments, you get a whole VM with it's own IP, so you are completely isolated from other users deployments.  
In the next months, dedicated deployments will allow to:
* Not specify limits for your services and let them dynamically share resources
* Get more control over the VM
* Expose non-HTTP services (like SQL DBs)