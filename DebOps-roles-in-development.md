This page is meant to be used to find other people that work on different DebOps roles and coordinate their development. You can add here links to organizations that have multiple roles, links to DebOps monorepo forks with a reference to a specific role you added, and so on.

When a role is ready to be merged, you can create a pull request against the [`debops/debops`](https://github.com/debops/debops/) repository for a review and merge.

### Contrib roles in the [`debops/debops`](https://github.com/debops/debops) repository

These roles are already merged in the monorepo, but they are not yet integrated with the main set of playbooks.

- [`apparmor`](https://github.com/debops/debops/tree/master/ansible/roles/apparmor) - role for [AppArmor](https://en.wikipedia.org/wiki/AppArmor) management
- [`bitcoind`](https://github.com/debops/debops/tree/master/ansible/roles/bitcoind) - role for [`bitcoind`](https://en.bitcoin.it/wiki/Bitcoind) service
- [`btrfs`](https://github.com/debops/debops/tree/master/ansible/roles/btrfs) - management of [brtfs](https://btrfs.wiki.kernel.org/index.php/Main_Page) [subvolumes](https://btrfs.wiki.kernel.org/index.php/Manpage/btrfs-subvolume)
- [`dropbear_initramfs`](https://github.com/debops/debops/tree/master/ansible/roles/dropbear_initramfs) - setup SSH access to a host during initramfs stage
- [`firejail`](https://github.com/debops/debops/tree/master/ansible/roles/firejail) - role for [Firejail](https://firejail.wordpress.com/) sandbox manager
- [`foodsoft`](https://github.com/debops/debops/tree/master/ansible/roles/foodsoft) - role for [Foodsoft](https://foodcoops.net/) application
- [`fuse`](https://github.com/debops/debops/tree/master/ansible/roles/fuse) - role for [FUSE](https://en.wikipedia.org/wiki/Filesystem_in_Userspace) management
- [`homeassistant`](https://github.com/debops/debops/tree/master/ansible/roles/homeassistant) - role for [Home Assistant](https://www.home-assistant.io/)
- [`kodi`](https://github.com/debops/debops/tree/master/ansible/roles/kodi) - role for [Kodi](https://kodi.tv/)
- [`snapshot_snapper`](https://github.com/debops/debops/tree/master/ansible/roles/snapshot_snapper) - role for [Snapper](http://snapper.io/) filesystem snapshot manager
- [`tor`](https://github.com/debops/debops/tree/master/ansible/roles/tor) - role for [Tor](https://www.torproject.org/) overlay network
- [`volkszaehler`](https://github.com/debops/debops/tree/master/ansible/roles/volkszaehler) - role for [Volkszaehler](https://github.com/volkszaehler/volkszaehler.org), an Open Source Smart Meter
- [`x2go_server`](https://github.com/debops/debops/tree/master/ansible/roles/x2go_server) - role for [X2Go](https://wiki.x2go.org/doku.php) server

### CipherMail repository
- [`dnsui`](https://gitlab.com/ciphermail/debops.dnsui) - role for [Opera DNS UI](https://github.com/operasoftware/dns-ui)
- [`matomo`](https://gitlab.com/ciphermail/debops.matomo) - role for [Matomo Analytics](https://matomo.org/)
- [`nut`](https://gitlab.com/ciphermail/debops.nut) - role for [Network UPS Tools](https://networkupstools.org/)
- [`openvpn`](https://gitlab.com/ciphermail/debops.openvpn) - role for [OpenVPN](https://openvpn.net/)
- [`postsrsd`](https://gitlab.com/ciphermail/debops.postsrsd) - role for [PostSRSd](https://github.com/roehling/postsrsd) Postfix Sender Rewriting Scheme daemon
- [`remirror`](https://gitlab.com/ciphermail/debops.remirror) - role for [remirror](https://github.com/yobert/remirror) caching proxy
- [`restic`](https://gitlab.com/ciphermail/debops.restic) - role for [Restic](https://restic.net/) backup software
- [`selfservicepassword`](https://gitlab.com/ciphermail/debops.selfservicepassword) - role for [LDAP Self Service Password](https://ltb-project.org/documentation/self-service-password)
- [`simplesamlphp`](https://gitlab.com/ciphermail/debops.simplesamlphp) - role for [SimpleSAMLphp](https://simplesamlphp.org/)

### [Beuth HRZ DebOps roles](https://gitlab.beuth-hochschule.de/HRZ-debops-roles) repository
- [`nav`](https://gitlab.beuth-hochschule.de/HRZ-debops-roles/nav) - role for [Network Administration Visualised](https://nav.uninett.no/)

### [DebOps @ CompraActiva.me](https://git.compraactiva.me/groups/debops)
- [`predictionio`](https://git.compraactiva.me/debops/ansible-nmm-predictionio/tree/master) - role for [Apache PredictionIO](https://predictionio.apache.org/)
- [`logstash`](https://git.compraactiva.me/debops/ansible-nmm-logstash/tree/master) - role for [Logstash](https://www.elastic.co/logstash)
- [`bareos_client`](https://git.compraactiva.me/debops/ansible-nmm-bareos-client/tree/master) role for Bareos backup client
- [`bareos_common`](https://git.compraactiva.me/debops/ansible-nmm-bareos-common/tree/master) - role for common Bareos configuration
- [`bareos_director`](https://git.compraactiva.me/debops/ansible-nmm-bareos-director/tree/master) - role for Bareos Director service
- [`bareos_s3`](https://git.compraactiva.me/debops/ansible-nmm-bareos-s3/tree/master) - role for [Bareos](https://www.bareos.org/en/) Amazon S3 integration
- [`bareos_storage`](https://git.compraactiva.me/debops/ansible-nmm-bareos-storage/tree/master) - role for Bareos Storage service
- [`bareos_webui`](https://git.compraactiva.me/debops/ansible-nmm-bareos-webui/tree/master) - role for Bareos Web interface
- [`mongodb_charts`](https://git.compraactiva.me/debops/ansible-nmm-mongodb-charts/tree/master) - role for [MongoDB Charts](https://docs.mongodb.com/charts/master/) tool
- [`rabbitmq`](https://git.compraactiva.me/debops/ansible-nmm-rabbitmq/tree/master) - role for [RabbitMQ](https://www.rabbitmq.com/) - obsoleted by `rabbitmq_server` role
- [`hbase`](https://git.compraactiva.me/debops/ansible-nmm-hbase/tree/master) - role for [Apache HBase](https://hbase.apache.org/)
- [`hadoop`](https://git.compraactiva.me/debops/ansible-nmm-hadoop/tree/master) - role for [Apache Hadoop](https://hadoop.apache.org/)
- [`strongswan`](https://git.compraactiva.me/debops/ansible-nmm-strongswan/tree/master) - role for [strongSwan](https://www.strongswan.org/) IPSEC VPN
- [`mongodb_server`](https://git.compraactiva.me/debops/ansible-nmm-mongodb-server/tree/master) - role for [MongoDB](https://www.mongodb.com/) service
- [`mongodb`](https://git.compraactiva.me/debops/ansible-nmm-mongodb/tree/master) - role for MongoDB client management
- [`aws`](https://git.compraactiva.me/debops/ansible-nmm-aws/tree/master) - role for various [Amazon Web Services](https://aws.amazon.com/) configuration
- [`sensu`](https://git.compraactiva.me/debops/ansible-nmm-sensu/tree/master) - role for [Sensu](https://sensu.io/)
- [`uchiwa`](https://git.compraactiva.me/debops/ansible-nmm-uchiwa/tree/master) - role for [Uchiwa](https://uchiwa.io/), a Sensu dashboard
- [`search_guard`](https://git.compraactiva.me/debops/ansible-nmm-search-guard/tree/master) - role for Elasticsearch [Search Guard](https://search-guard.com/) plugin
- [`php_sqlsrv`](https://git.compraactiva.me/debops/ansible-nmm-php-sqlsrv/tree/master) - role for [Microsoft SQL drivers](https://www.microsoft.com/en-us/download/details.aspx?id=20098) for PHP
- [`filebeat`](https://git.compraactiva.me/debops/ansible-nmm-filebeat/tree/master) - role for [Filebeat](https://www.elastic.co/beats/filebeat)
- [`confluence`](https://git.compraactiva.me/debops/ansible-nmm-confluence/tree/master) - role for [Atlassian Confluence](https://www.atlassian.com/pl/software/confluence)
- [`jira`](https://git.compraactiva.me/debops/ansible-nmm-jira/tree/master) - role for [Atlassian Jira](https://www.atlassian.com/pl/software/jira)
- [`grafana`](https://git.compraactiva.me/debops/ansible-nmm-grafana/tree/master) - role for [Grafana](https://grafana.com/)
- [`nexus`](https://git.compraactiva.me/debops/ansible-nmm-nexus/tree/master) - role for [Nexus Repository Manager](https://www.sonatype.com/nexus-repository-oss) (OSS)
- [`proxmox_lxc`](https://git.compraactiva.me/debops/ansible-nmm-proxmox-lxc/tree/master) - management of LXC containers in [Proxmox](https://pve.proxmox.com/wiki/Linux_Container)
- [`android_sdk`](https://git.compraactiva.me/debops/ansible-nmm-android-sdk/tree/master) - role for [Android SDK](https://developer.android.com/studio)
- [`spark`](https://git.compraactiva.me/debops/ansible-nmm-spark/tree/master) - role for [Apache Spark](https://spark.apache.org/)
- [`gpg`](https://git.compraactiva.me/debops/ansible-nmm-gpg/tree/master) - role for GPG key management
- [`oracle_java`](https://git.compraactiva.me/debops/ansible-nmm-oracle-java/tree/master) - role for [Oracle Java](https://java.com/)
- [`codoforum`](https://git.compraactiva.me/debops/ansible-nmm-codoforum/tree/master) - role for [Codoforum](https://codoforum.com/)
- [`graphite`](https://git.compraactiva.me/debops/ansible-nmm-graphite/tree/master) - role for [Graphite](https://graphiteapp.org/)
- [`kibana`](https://git.compraactiva.me/debops/ansible-nmm-kibana/tree/master) - role for [Kibana](https://www.elastic.co/kibana) - obsoleted by `kibana` role
- [`jenkins`](https://git.compraactiva.me/debops/ansible-nmm-jenkins/tree/master) - role for [Jenkins](https://www.jenkins.io/)
- [`openvz_ct`](https://git.compraactiva.me/debops/ansible-nmm-openvz-ct/tree/master) - management of [OpenVZ](https://openvz.org/) containers
- [`ansible_controller`](https://git.compraactiva.me/debops/ansible-nmm-ansible-controller/tree/master) - Ansible Controller management role
- [`golang`](https://git.compraactiva.me/debops/ansible-nmm-golang/tree/master) role for [Go language](https://golang.org/) environment - obsoleted by `golang` role
- [`composer`](https://git.compraactiva.me/debops/ansible-nmm-composer/tree/master) - role for [PHP Composer](https://getcomposer.org/) - obsoleted by `php` role

### [ypid roles](https://github.com/ypid?tab=repositories)

- [`borgbackup`](https://github.com/ypid/debops/tree/add/debops.borgbackup/ansible/roles/borgbackup) - Role for [BorgBackup](https://www.borgbackup.org/), [GitHub issue about the role](https://github.com/debops/debops/issues/792)
- [`dm`](https://github.com/ypid/ansible-dm/tree/master) - Role to configure different display managers
- [`firefly`](https://github.com/ypid/debops/tree/add/debops.firefly/ansible/roles/debops.firefly) - Role for [Firefly III](https://firefly-iii.org/), see https://github.com/debops/debops/pull/1107 for previous discussion.
- [`jellyfin`](https://github.com/ypid/debops/tree/add/jellyfin/ansible/roles/jellyfin) - Role for [Jellyfin](https://jellyfin.org/)
- [`mandos`](https://github.com/ypid/ansible-mandos) - Role for [Mandos](https://www.recompile.se/mandos)
- [`nodered`](https://github.com/ypid/debops/tree/add/nodered/ansible/roles/nodered) - Role for [Node-RED](https://nodered.org/)
- [`plymouth`](https://github.com/ypid/ansible-plymouth/tree/master) - Role to configure [plymouth](https://wiki.debian.org/plymouth)
- [`searx`](https://github.com/ypid/debops/tree/add/searx/ansible/roles/searx) - Role for [searx](https://searx.github.io/searx/)
- [`wireguard`](https://github.com/ypid/ansible-wireguard/tree/prepare-for-debops) - Role for [WireGuard](https://www.wireguard.com/)

See also https://github.com/ypid/ypid-ansible-common/tree/master/roles_ypid

### Roles in the [`debops/debops-contrib`](https://github.com/debops/debops-contrib/) repository

This repository is/was meant for Ansible roles that manage non-free or commercial applications. They might be merged in the future into the main DebOps monorepo for better visibility, in a `contrib/` subdirectory.

- [`eset_server`](https://github.com/debops/debops-contrib/tree/master/ansible/roles/debops-contrib.eset_server) - role for the [ESET Remote Administrator](https://www.eset.com/int/business/remote-administrator/download/) server component
- [`eset_webconsole`](https://github.com/debops/debops-contrib/tree/master/ansible/roles/debops-contrib.eset_webconsole) - role for [ESET Remote Administrator Web Console](https://www.eset.com/int/business/remote-administrator/) component

### Roles in the [`debops-contrib`](https://github.com/debops-contrib/) GitHub organization

This organization was used to hold third-party Ansible roles when DebOps was split into multiple `git` repositories. Many of the included roles were merged into DebOps since, or obsoleted by new implementations in DebOps. The list below contains remaining roles that don't have equivalents in DebOps yet.

- [`openvpn`](https://github.com/debops-contrib/ansible-openvpn) - role for OpenVPN service
- [`sentry`](https://github.com/debops-contrib/ansible-sentry) - role for [Sentry](https://sentry.io/) monitoring service (outdated / unmaintained)
- [`checkmk_agent`](https://github.com/debops-contrib/ansible-checkmk_agent) - role for [check_mk monitoring agent](https://checkmk.com/cms_wato_monitoringagents.html)
- [`checkmk_server`](https://github.com/debops-contrib/ansible-checkmk_server) - role for [check_mk](https://checkmk.com/) monitoring service
- [`collectd`](https://github.com/debops-contrib/ansible-collectd) - role for [collectd](https://collectd.org/) service
- [`elasticbeats`](https://github.com/debops-contrib/ansible-elasticbeats) - role for [Beats](https://www.elastic.co/beats/) service by Elastic
- [`gdnsd`](https://github.com/debops-contrib/ansible-gdnsd) - role for [gdnsd](https://gdnsd.org/) DNS server
- [`varnish`](https://github.com/debops-contrib/ansible-varnish) - role for [Varnish HTTP Cache](https://varnish-cache.org/) service
- [`lam`](https://github.com/debops-contrib/ansible-lam) - role for [LDAP Account Manager](https://www.ldap-account-manager.org/lamcms/) application