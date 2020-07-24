This page is meant to be used to find other people that work on different DebOps roles and coordinate their development. You can add here links to organizations that have multiple roles, links to DebOps monorepo forks with a reference to a specific role you added, and so on.

When a role is ready to be merged, you can create a pull request against the [`debops/debops`](https://github.com/debops/debops/) repository for a review and merge.

### Proposed roles

- [CipherMail repository](https://gitlab.com/ciphermail)
  - [`rspamd`](https://gitlab.com/ciphermail/debops.rspamd) - role for [Rspamd](https://rspamd.com/)
  - [`simplesamlphp`](https://gitlab.com/ciphermail/debops.simplesamlphp) - role for [SimpleSAMLphp](https://simplesamlphp.org/)
  - [`selfservicepassword`](https://gitlab.com/ciphermail/debops.selfservicepassword) - role for [LDAP Self Service Password](https://ltb-project.org/documentation/self-service-password)
  - [`dhcpd`](https://gitlab.com/ciphermail/debops.dhcpd) - a redesigned role for [ISC DHCP server](https://www.isc.org/dhcp/)

List of ideas, proposals and changes for existing roles

* debops.apt
  * Allow installation of .deb packages. See https://docs.ansible.com/ansible/2.7/modules/apt_module.html?highlight=deb
* debops.python
  * Allow installation of pip packages and not just Debian/Apt python-$name packages