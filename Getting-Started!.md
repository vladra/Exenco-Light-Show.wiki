
# Getting Started!


### Step 1: Download

Download the most recent release [here](https://github.com/vladra/Exenco-Light-Show/releases). Make sure the release is for your server's version of Minecraft (the tag will say something like mc1.21.6); your server also must be running on Paper or Spigot. Drop the .jar into your server's plugins folder.

### Step 2: Configure 

You probably need to edit your config.json file (which should be generated the first time you start your server with this plugin installed).  You can find a sample of this file [here](https://github.com/vladra/Exenco-Light-Show/blob/main/Light-Show/src/main/resources/config.json). [Future: will add a configuration page on the wiki. For now, please look at the source code :( ] For initial setup, all that matters immediately is the ArtNet section of your config. Please look for the following fields:
```
"Address": {
"Ip": "127.0.0.1",
"Port": 6454 
}
```  
Here you will need to change the IP and port that your server is reading Art-Net data from. This is, by default, set to be your local IP address and the 6454 port (the default port for many lighting controllers). This field may not need to be changed if you are running your server and Art-Net server locally. If it is an external address, you may need to do some additional work and use the Redirector. [Future: will add an Art-Net page on the wiki. For now, please read the source code :( ] If you aren't sure what to do, leave this as it is for the time being. 


### Step 3: Receiving Art-Net packets on your server

Once you have set up Art-Net to use the desired IP address, you simply need to run /show reload to reload your config and then /show start to start receiving Art-Net packets. Currently, you will receive an error if the IP and port is already being used--if this is the case, please temporarily stop sending Art-Net data from your lighting software, once again attempt to start Art-Net locally, then start sending Art-Net data again. 


### Step 4: Programming your show

To program a show you will need to have at least a surface-level understanding of the DMX512 protocol (see my explanation [here](https://github.com/vladra/Exenco-Light-Show/wiki/DMX512-Protocol-Overview)) and how to use a lighting console. This plugin does not support controlling lights in-game and requires a network connection to a lighting console via Art-Net. The original creator of this plugin recommended MagicQ, Dot2, GrandMA2, or GrandMA3 and provided MagicQ .hed and .d4 files to patch your lights with. There is a list of controllers that support Art-Net on this page if you are curious about alternatives: https://dmxking.com/m/support/13-control-software/80-artnet-sacn-software. 

Once you have the software set up, and after you have started the show in Minecraft, you will need to configure it to send Art-Net output (not input) on the same IP address and port. If you don't see a port listed, the software more than likely already has it configured to 6454. 

Now you can patch a light! The plugin currently offers 11 different types of fixtures: Beacon, BlockChanger, BlockUpdater, Command, Crystal, Firework, FogMachine, Logo, MovingHead, ParticleFlare, and SongSelector. Please view details about the fixtures [here](https://github.com/vladra/Exenco-Light-Show/wiki/Fixtures). 

We can get started by creating and addressing a very simple fixture: the BlockChanger fixture. This fixture only one DMX address and has the state of ON or OFF. If desired, you can patch this light in your software as a generic dimmer, but it is not necessary. Let's try creating a BlockChanger at the first empty address, 1. 

There are two ways to create lights in your game. The first option is to directly modify the .json files found in the Light-Show/DmxEntries folder yourself, or you can add it via version 2.0.0's sign feature. 

Here is the syntax for creating a fixture with a sign:
```
[Fixture]
Address
FixtureName
XOffset YOffset ZOffset
```

As such we can create the following sign to create a fixture in our world (with a Y offset so as to not destroy the sign):

![Image of a sign example](https://i.imgur.com/1HObylo.png)

When a fixture is successfully created the [Fixture] tag will change colors and you will get a confirmation message in the chat.

Once this has been done, you should now be able to bring up the channel 1 fader on your lighting controller to turn on your lamp. If you want to do something a bit more complicated than that, please see the wiki page for each of the fixtures! 


### Step 5: Shutting down your show

/show stop will shut down your show. 





