Spoofing is a common exploit by malicious players to gain administrative permission in your bungeecord as detailed [here](https://www.spigotmc.org/wiki/firewall-guide/). A standard solution to the problem is using IPTables. BloomManager has a configuration feature that automatically unifies new proxies in the IPTables rules of all dedicated servers. This protects the actual servers, such as hubs, instantiated by BloomManager from being accessed by clients outside your network. 

This feature is recommended if you don't have another spoofing solution like BungeeGuard.

# Setup
Verify iptables is installed by running the command `iptables` in terminal. 

Afterward, set the BloomManager configuration value `iptables:` as true. 
- If you're using the same start.sh from the example configuration, you're done!
- Otherwise, you must have an existing iptables chain titled "bungee" before the proxy starts. This chain will be appended to with the IPs of other proxies in your network running BloomManager.
