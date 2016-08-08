#### Overview
orbit-hk2 uses yaml configurations based on [snakeyaml](https://bitbucket.org/asomov/snakeyaml). 

#### Load Order
Orbit configurations are loaded in a specific order listed below.
Values from earlier configurations are overridden when the key is specified in a later configuration.

1. `classpath:/conf/orbit.yaml`
2. `/orbit/orbit.yaml`
3. `/usr/local/orbit/orbit.yaml`
4. `/opt/orbit/orbit.yaml`
5. `/etc/orbit/orbit.yaml`
6. `/etc/opt/orbit/orbit.yaml`
7. `$USER_HOME/orbit/orbit.yaml` e.g. *`/Users/joeh/orbit/orbit.yaml`*
8. `orbit.configFile` e.g. *`-Dorbit.configFile=~/Documents/orbit.yaml`*