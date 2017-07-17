### Source the environment
```
source /etc/sysconfig/panda_server
source /etc/sysconfig/panda_jedi
```

### Test a TaskBuffer function
```
from pandajedi.jedicore.JediTaskBufferInterface import JediTaskBufferInterface
tb_if = JediTaskBufferInterface()
tb_if.setupInterface()
tb_if.FUNCTION_NAME(PARAMS)
```

### Test a JediDBProxy function
```
from pandajedi.jedicore.JediDBProxy import DBProxy
from config import panda_config
proxy = DBProxy()
proxy.connect(panda_config.dbhost, panda_config.dbpasswd, panda_config.dbuser, panda_config.dbname)
proxy.FUNCTION_NAME(PARAMS)
```

