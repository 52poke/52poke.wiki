We plan to use Linode Kubernetes Engine for future deployment of 52Poké. However there might be some blocking issues requiring manually logging-into the managed Linodes to do some configuration. Such as:

- Install `nfs-common` to allow using NFS for program files of `52poke-www` and `52poke-forums`.

A terraform `null_resource` with `remote-exec` could be used to automate this process. Prior to this, we need a small program to provision LKE Linodes to add SSH keys from Linode account.

## Load balancing

Linode NodeBalancer should be ideal for load balancing ingress controller. However it doesn't support PROXY protocol yet (as of Jan 2020). 52Poké Wiki uses client IP (both IPv4 and IPv6) to prevent vandalism. In the meantime, the ingress controller service can be published with NodePort and load balanced with HAProxy.