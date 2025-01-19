An example BloomManager configuration using Velocity as the proxy and PaperSpigot backend servers.

# Downloads
As plugin jars can't be included by default, please download the following proxy plugins: 
- [PlayerBalancer](https://github.com/BGHDDevelopment/PlayerBalancer/releases) (**You must download PlayerBalancer-Velocity for this example setup**) (configured for version 2.3.6)
- [RedisBungee(ValioBungee)](https://github.com/ProxioDev/ValioBungee/releases) (**You must download RedisBungee-Proxy-Velocity for this example setup**) (configured for version 0.12.4) 
- BloomManager-Velocity

# Option 1 (click to download)
This "easier" option does not show the docker image-building process. Since this setup doesn't allow you to modify the files on the example docker images, the Restart Script feature isn't natively supported. 

Unzip the files of option 1 into its own folder.

Drag and drop the downloaded plugin jars from above into the `velocity/plugins` directory.


# Option 2 (click to download)
This option shows you an example of building the docker images, also allowing you to enable the [Restart Script](https://github.com/TheBloom46/bloommanager-wiki/wiki/Restart-Script) functionality.

Unzip the files of option 2 into its own folder.

Please enter the root directory of the option directory with command line docker installed. 

Follow the rest of the instructions in "Option 1." 

