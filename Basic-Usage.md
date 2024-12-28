You should only have one proxy (bungeecord, waterfall, or velocity) on each node (dedicated server) on your network, connected by RedisBungee. 

The basic commands:

`/servers create <name> <ram> <sections>` 
- This creates a server on the node on which this command is run
- ex. `/servers create hubna 3000 hubs

`/servers remove <name>`
- This allows you to remove a BloomManager server regardless of your chosen proxy
- ex. `/servers remove hubna_xquiv`

`/servers clear`
- Remove every server created by BloomManager

`/servers list`
- List every server created by BloomManager

`/servers connect <name>`
- Connect to any server by name