We plan to use Terraform to manage our IaaS infrastructure, such as Linode instances. As Terraform Linode Provider doesn't support Linode Kubernetes Engine yet, the instances are imported to Terraform after creating LKE cluster.

Currently we also have a [lke-nodes-bootstrap](https://github.com/mudkipme/52poke/blob/master/terraform/modules/linodes/lke-nodes-bootstrap.tf) provisioner to install `nfs-common`.

## References

- [Import Existing Infrastructure to Terraform](https://www.linode.com/docs/applications/configuration-management/import-existing-infrastructure-to-terraform/)
- [Create a Terraform Module](https://www.linode.com/docs/applications/configuration-management/create-terraform-module/)