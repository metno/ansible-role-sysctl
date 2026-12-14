sysctl
======

Role for handling `/etc/sysctl.d/*.conf` files. Applies new sysctl setting on run.

Version
-------

* `4.0.1` --- Added support for ansible 2.22
* `4.0.0` --- Added support for ubuntu 26.04, removed support for ubuntu 20.04
* `3.1.1` --- Updated molecule test setup
* `3.1.0` --- Added support for RHEL10. The role now supports os_family = redhat.
* `3.0.2` --- Move testing to Ansible Molecule
* `3.0.1` --- Update support for Fedora CoreOS to v41 (and remove older versions)
* `3.0.0` --- Add Unsible-core 2.16. Removed support for Ubuntu xenial and bionic
* `2.2.0` --- Add Ubuntu 24.04 noble support
* `2.1.2` --- Allow Fedora CoreOS 39
* `2.1.1` --- bug fix, ansible-lint
* `2.1.0` --- add Fedora CoreOS support
* `2.0.0` --- updated for ansible 2.12.9
* `1.5.0` --- add RHEL9 and CentOS Stream 8 support
* `1.4.0` --- add jammy support; remove centos8 support
* `1.3.0` --- add rhel8 support; remove trusty and centos6 support
* `1.2.0` --- remove ubuntu precise from testing
* `1.1.0` --- added ubuntu focal, 20.04
* `1.0.2` --- tested with Ansible 2.9.11
* `1.0.1` --- prepare for github
* `1.0.0` --- initial role
* `master` --- latest development version

Requirements
------------

This role supports

* RedHat Based OS, version 8,9,10
* Ubuntu 22.04, 24.04 and 26.04
* CentOS 7
* CentOS Stream 8
* Fedora CoreOS 41

Role Variables
--------------


* `sysctl_d` --- nested dictionary, key is filename in `/etc/sysctl.d`, value is dictionary with sysctl key and values, default `{}`
* `sysctl_exclusive` --- remove foreign files in `/etc/sysctl.d` - require reboot, default `false`

Dependencies
------------

None.

Example Playbook
----------------

Example variables is optimized 10G <100ms network. Enable qdisk `fq` on servers, `fq_codel` on routers, ie. VM hosts. Not enabled in example since this role should work on legacy OSes.

    - hosts: servers
      roles:
         - role: sysctl
           sysctl_d:
             50-network-100ms.conf:
               net.core.rmem_max: 67108864
               net.core.wmem_max: 67108864
               net.ipv4.tcp_rmem: 4096 87380 33554432
               net.ipv4.tcp_wmem: 4096 87380 33554432
               net.ipv4.tcp_mtu_probing: 1
               #net.core.default_qdisc: fq
            60-fast-start.conf:
               net.ipv4.tcp_slow_start_after_idle: 0

Testing
-------

Testing is done using Ansible Molecule. It uses our libvirt-provision role as backend.

Testing is done on Almalinux and Ubuntu.

To run test:

```bash
molecule test
```

To run test step by step run:

```bash
molecule create
molecule converge
molecule idempotence
molecule verify
molecule destroy
```

License
-------

GPLv2

Author Information
------------------

Created 2020 by IT Infrastructure at MET Norway

Contactpoint: [IT Infrastructure Basis Team](mailto:it-is-basis@met.no)

###### set vim: spell spelllang=en:
