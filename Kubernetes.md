We plan to use Linode Kubernetes Engine for future deployment of 52Poké. However there might be some blocking issues requiring manually logging-into the managed Linodes to do some configuration. Such as:

- Install `nfs-common` to allow using NFS for program files of `52poke-www` and `52poke-forums`.

A terraform [`null_resource`](https://github.com/mudkipme/52poke/blob/master/terraform/modules/linodes/lke-nodes-bootstrap.tf) with `remote-exec` could be used to automate this process. Prior to this, we need a [small program](https://github.com/mudkipme/lke-ssh-key) to provision LKE Linodes to add SSH keys from Linode account.

## Planned Services

|Service|Image|Replicas|CPU|Memory|Volume|
|-------|-----|--------|---|------|------|
|52poke-wiki|[mudkip/52poke-wiki](https://github.com/mudkipme/meltan/tree/master/52poke-wiki), [mudkip/poolcounter](https://github.com/mudkipme/meltan/tree/master/poolcounter)|2|1.5|512Mi|-|
|pokeapi|mudkip/pokeapi|1|100m|512Mi|-|
|redis|redis|1|100m|512Mi|-|
|52poke-www|wordpress:php7.2-fpm, nginx|1|100m|256Mi|-|
|52poke-paradise-legacy|mudkip/52poke-paradise-legacy|1|50m|128Mi|-|
|52poke-forums-legacy|mudkip/52poke-forums-legacy|1|50m|128Mi|-|
|52poke-forums|mudkip/nodebb|1|250m|256Mi|-|
|memcached|memcached|1|100m|256Mi|-|
|mongo|mongo|1|100m|256Mi|20GB|
|klinklang|[mudkip/klinklang](https://github.com/mudkipme/klinklang)|1|100m|256Mi|-|
|nginx-52w|mudkip/nginx|1|200m|512Mi|10GB|
|nginx-media|mudkip/nginx|1|200m|512Mi|20GB|
|postgres|postgres|1|100m|256Mi|10GB|
|mysql|mysql|1|500m|1.5Gi|50GB|
|mysql-pc|mariadb|1|100m|512Mi|5GB|
|kafka|confluentinc/cp-kafka|1|250m|768Mi|2GB|
|logstash|logstash:7.5.2|1|250m|512Mi|-|
|es-mediawiki|elasticsearch:6.8.6|1|500m|1.5Gi|10GB|
|timburr|[mudkip/timburr](https://github.com/mudkipme/timburr)|1|100m|512Mi|-|
|elasticsearch-logging|elasticsearch:7.5.2|1|250m|1Gi|5GB|
|kibana|kibana:7.5.2|1|250m|256Mi|-|
|zookeeper|zookeeper|1|100m|128Mi|-|

## Load balancing

Linode NodeBalancer should be ideal for load balancing ingress controller. However it doesn't support PROXY protocol yet (as of Jan 2020). 52Poké Wiki uses client IP (both IPv4 and IPv6) to prevent vandalism. In the meantime, the ingress controller service can be published with NodePort and load balanced with HAProxy.

## Logging

Consider to use [fluentd](https://docs.fluentd.org/v/0.12/articles/kubernetes-fluentd) and elasticsearch.