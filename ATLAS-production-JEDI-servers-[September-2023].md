## Instance overview

### Operating systems and python versions
We are currently running a combination of CentOS7 and ALMA9 instances, while the Linux future is being defined and we complete the migration.

* CentOS7 nodes use python3.10
* ALMA9 nodes use python3.11

### Node aliases

Our PanDA server nodes have the aliases `atlas-jedi-<2 digit number>.cern.ch`.

CentOS7 nodes are currently `00` to `07`.
ALMA9 nodes are currently `08`.

## Installation

Full installation guide can be found under: https://panda-wms.readthedocs.io/en/latest/installation/jedi.html. The objective of this wiki is just to give an overview of the ATLAS production instances.

### Python virtual environment

System env variable: `VIRTUAL_ENV`

Location: `/opt/panda`

```
[CENTOS7 NODE]# /opt/panda/bin/python -V
Python 3.10.7
```

The JEDI code will be under: `/opt/panda/lib/python3.10/site-packages/pandajedi`

```
[ALMA9 NODE]# /opt/panda/bin/python -V
Python 3.11.2
```
The PanDA code will be under: `/opt/panda/lib/python3.11/site-packages/pandajedi`


### Installing and updating the code

The first time you install the code, you will want to bring in all `atlasprod` dependencies to install e.g. cx_oracle and the Rucio client:

```
/opt/panda/bin/pip install panda-jedi[atlasprod]
```

In order to install just the latest PanDA server code from github:

```
/opt/panda/bin/pip install --no-deps --force-reinstall git+https://github.com/PanDAWMS/panda-jedi.git
```

## `systemd` services

The environment for systemd services has to be passed in a new format. The environment file is `/etc/sysconfig/panda_jedi_env`.

The systemd service unit file is `/etc/systemd/system/panda_jedi.service`

**The very first time after setting up a machine, you need to enable the services.**
```
systemctl enable panda_jedi.service
```

You can also start/stop/restart the service like:
```
# systemctl start panda_httpd.service
# systemctl stop panda_httpd.service
# systemctl restart panda_httpd.service
```

Systemd will not print anything out to the console during a start. Instead you need to query the output by running:
```
# systemctl status panda_jedi.service
```
Here you will find information, for example if the DB Schema check was passed.

If there are issues starting the service, you can get additional information using `journalctl`.
```
# journalctl -xeu panda_jedi.service
```
