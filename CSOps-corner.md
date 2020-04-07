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
PanDA configurations: https://gitlab.cern.ch/ai/it-puppet-module-vopandaconfig

