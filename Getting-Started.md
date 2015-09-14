**This is a small Tutorial, which teachs you, how to get started.**

### Installation-Guide

_This guide is also included in README.txt in your downloaded BungeeBridge.zip!_  
1. Download BungeeBridge.zip from the <a href="https://www.spigotmc.org/resources/bungeebridge.5820/">project page!</a>  
2. Unzip the File and copy BungeeBridge_Client.jar to `Spigot/plugins/` and BungeeBridge_Server.jar to `Bungeecord/plugins/`!  
3. Start your Bungeecord-Instance and Spigot-Server!  
4. Stop your Bungeecord-Instance and Spigot-Server!  
5. Look into the plugins-folders of Spigot & Bungeecord  
6. Edit the config.ymls to your need! <a href="https://github.com/dommi2212/BungeeBridge/wiki/Getting-started#configuration-guide">(See below)</a>  
7. You're done! Now you can look for plugins, that use this API or code one yourself! ;)  

### Configuration-Guide

_Spigot:_  

| Setting: Default-Value       | Description                                                             |
|------------------------------|-------------------------------------------------------------------------|
| configversion: _[Version]_   | The version of the plugin after last restart. **Don't touch this!**     |
| host: localhost              | URL of BungeeBridgeServer                                               |
| port: 7331                   | Port of BungeeBridgeServer¹                                             |
| securitymode: 'OFF'          | SecurityMode of the System ¹ <a href="https://github.com/dommi2212/BungeeBridge/wiki/Getting-started#securitymode">(See below)</a>                                |
| pass: _[Generated Password]_ | Password ²                                                              |
| updateinterval: 2            | Interval to send 'PacketKeepAlive' ³                                    |
| packetlogger: true           | Whether packets should be logged and be accessible using /PacketManager |
| notify-bungee                |                                                                         |
| &nbsp;&nbsp;&nbsp;&nbsp;chat: true               | Whether Chat-Events should be forwarded to BungeeBridgeS ⁴              |
| &nbsp;&nbsp;&nbsp;&nbsp;command: true            | Whether Command-Events should be forwarded to BungeeBridgeS ⁴           |

_Bungeecord:_  

| Setting: Default-Value       | Description                                                         |
|------------------------------|---------------------------------------------------------------------|
| configversion: _[Version]_   | The version of the plugin after last restart. **Don't touch this!** |
| port: 7331                   | The port to listen for packets ¹                                    |
| securitymode: 'OFF'          | SecurityMode of the System ¹ <a href="https://github.com/dommi2212/BungeeBridge/wiki/Getting-started#securitymode">(See below)</a>                            |
| pass: _[Generated Password]_ | Password ²                                                          |

¹ Has always to be the same in all configs (Spigot and Bungeecord)!  
² Has always to be the same in all configs (Spigot and Bungeecord), if SecurityMode is set to "PASS" or "CIPHER"! <a href="https://github.com/dommi2212/BungeeBridge/wiki/Getting-started#securitymode">(See below)</a>   
³ Higher values may increase performance, but also decrease accuracy of some packets!  
⁴ "false" may increase performance, but can prevent some plugins from working, if they need those events!  

### SecurityMode

The SecurityMode specifies, how packets are secured from being read/modified/sent from hackers outside the system!  
_Please Note: The author isn't liable for any damage done or not prevented by this system! <a href="https://github.com/dommi2212/BungeeBridge/blob/master/LICENSE#L15-L21">(See LICENSE.txt)</a>_

| SecurityMode | Description                                                                                                                                               |
|--------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------|
| OFF          | No security for packets is granted!<br>**You must protect your ports or you're very likely to get hacked!**                                                   |
| PASS         | All packets include a password!<br>**The option "pass" has always to be the same value in all configs!**                                                      |
| CIPHER       | All packets are encrypted before sending!<br>**The option "pass" has always to be the same value in all configs!**<br>**This option may slow down your network!** |

**Don't use different SecurityModes in one System! This will prevent BungeeBridge from working!**

