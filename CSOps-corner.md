### Commands
Disable puppet
```
puppet agent --disable 'reason for disabling puppet'
```

Enable puppet
```
puppet agent --enable
```

Apply puppet
```
puppet agent -t
```

Take a PanDA server out of load balancing
```
touch /etc/iss.nologin
```

### Links

* Puppet templates: [https://gitlab.cern.ch/ai/it-puppet-hostgroup-vopanda](https://gitlab.cern.ch/ai/it-puppet-hostgroup-vopanda)
* PanDA configurations: [https://gitlab.cern.ch/ai/it-puppet-module-vopandaconfig](https://gitlab.cern.ch/ai/it-puppet-module-vopandaconfig)

