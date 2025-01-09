# Prelude
Verify you have a working BungeeCord or Velocity proxy with functional RedisBungee and PlayerBalancer configurations. 
- **Recommended:** Find a fully working example setup of BloomManager [here](https://github.com/TheBloom46/bloomanager-wiki/wiki/Example-Configuration)

BloomManager has been tested and designed to work with a proxy on every dedicated server within your network. _Feel free to experiment with other setups, although support isn't officially offered with system administration-related tasks_

To begin, only use one dedicated server with a single proxy to verify your BloomManager setup works.

# Configuration
The configuration will be generated upon the first load of BloomManager. Please verify that the version installed corresponds to your proxy.

Below is a description of each configuration value: 

`host: <value>`
- The IP of your Redis database

`port: <value>`
- The port of your Redis database

`password: <value>`
- The password of your Redis database

`ssl: <true/false>`
- If SSL should be enabled
- Please use a Java keystore included within the startup args of your proxy to store the CA certificate of your Redis database

`initialStartsWith: <value>`
- The first letters of the servers a player will be connected to when they connect to the network
- For example, `initialStartsWith: queue` would connect users to a server named "queuena_xzciv" or "queuena_akvlp"

`lowerPort: <value>`
- The lower bound of port generation
- Must be higher than 1023 as those are usually system ports
- For example, `lowerPort: 25580` 

`upperBound: <value>`
- The upper bound of port generation
- Must be lower than 65535 as that's the limit of computer ports
- **Be sure there are plenty of values available between lowerPort and upperPort, as the server creation process can be hindered if all ports are taken**
- For example, `upperPort: 27000` 

`mountBind: <true/false>`
- If mount bind should be enabled
- Review https://github.com/TheBloom46/bloomanager-wiki/wiki/Mount-Bind for more information

`directories: <list>`
- The directories for mount bind. This value is null by default and should be filled if mountBind is true.
- ex.
> `directories: `

> `- /home/nodeSetup/dependencies/Essentials.jar`

`iptables: <true/false>`
- If IPTables should be enabled
- Review https://github.com/TheBloom46/bloomanager-wiki/wiki/IPTables for more information

# Docker
### Installing Docker
Review https://docs.docker.com/engine/install/ to install docker
- Verify docker is on with the command `docker` in terminal 

BloomManager will function incorrectly if docker engine is not online during runtime.

### Docker Images

# Finished 
Thank you for buying and using BloomManager!
Click [here](https://github.com/TheBloom46/bloomanager-wiki/wiki/Commands) for command usage