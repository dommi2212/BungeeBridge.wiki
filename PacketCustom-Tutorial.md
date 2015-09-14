**This is a small Tutorial, which teachs you, how to use PacketCustoms.**

### What are PacketCustoms?  
PacketCustoms are the possibility for you to add you own packets to BungeeBridge. Just extending the class "Bungeepacket", wouldn't work, as you have to specify the type of the packet as a enum-constant of type `me.dommi2212.BungeeBridge.BungeePacktType`!

### Here is a simple example:

_This will ask Bungeecord for some cookies ;)_

_Spigot:_  
```
String request = "I want cookies!"; //1  
PacketCustom packet = new PacketCustom("Cookie-Channel", (Object) request); //2  
String answer = (String) packet.send(); //3  
System.out.println(answer); //4  
```
1. Create a request respectively a subject. This may be any class, that Bungeecord knows.    
2. Create a new "PacketCustom" with an unique Channel-Name (You should name it like your Plugin) and the subject.    
3. Send the packet (After this step the executing Thread is on hold, whilst BungeeBridgeServer is processing the packet) and cast the answer to the value, that you expect BungeeBridgeS to return. (Here: String)  
4. Process the answer in any way you like. (Here: Writing it to the console.)  

_Bungeecord:_  
```
@EventHandler //1  
public void onPacketCustomRecieve(CustomPacketRecieveEvent e) { //2  
    if(e.getChannel().equalsIgnoreCase("Cookie-Channel")) { //3  
        String subject = (String) e.getSubject(); //4  
        if(subject.equalsIgnoreCase("I want cookies!") {  //5  
            e.setAnswer((Object) "Here you are!")); //6  
        }  
    }  
}
``` 

1.  Register an Listener for _CustomPacketRecieveEvent_ in your Bungeecord-Plugin.  
2.  Listen for PacketCustoms.  
3.  Check whether the channel of the incoming packet is owned by us.  
4.  Get the sent subject/request and cast it to the type, that you put into the packet before. (Here: String)  
5.  Process the request.  
6.  Set the answer to anything you want. The returned value has to have the same type as Spigot expects. (Here: String)  