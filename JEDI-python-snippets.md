### Test a TaskBuffer function
```
```

### Test a JediDBProxy function
```
from pandajedi.jedicore.JediDBProxy import DBProxy
from config import panda_config
proxy = DBProxy()
proxy.connect(panda_config.dbhost, panda_config.dbpasswd, panda_config.dbuser, panda_config.dbname)
proxy.FUNCTION_NAME(PARAMS)
```

