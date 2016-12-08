**This plugin sends data to a PHP server that displays player positions, direction, whether the player is in a vehicle or dead. The web version is required to use this!!!**

**[WEB Version Here](https://github.com/Alec123445/DynmapSource/releases/tag/v0.4-Web)** current version is v0.4 latest plugin build is required.
 
Dynmap
If you cannot figure out how to set up the php server I will update this description of how to do it.
I use **[EasyPHP WebServer](http://www.easyphp.org/)** if you use EasyPHP devserver you cannot access the webpage from other computers only at 127.0.0.1.
 
I will make a video on how to do this.
Plus EasyPHP webserver is only on Windows
Im sure you could find something else that would do it on linux but your on your own if you do that.
 
Put the dynmap.dll in your plugins folder
Start server so server creates config file.
goto **http://www.easyphp.org/** and download WEBSERVER otherwise it will not be visible on computers other than host computer
Install EasyPHP Webserver
Download **[this](https://github.com/Alec123445/DynmapSource/releases/tag/v0.4-Web)** and copy the contents of the web folder into www folder in EasyPHP webserver folder
Start EasyPHP webserver go down to the toolbar in the bottom right of windows and click up arrow and find the easyphp icon. Right click and click dashboard.
Here you need to install php through the dashboard and find the url to your webserver for example **http://192.168.1.101:888** < note the :888 is the port so you need to port forward this port. I would port forward UDP and TCP because i don’t know which it is. Also note that some ISPs’ block port 80 from being port forwarded unless you have a enterprise connection or something. Port 80 is the default for web browsing.
Document root is the folder you need for step 5
In the rocket\dynmap config define the url of your webserver where it askes for it. Make sure to add the :port after and i recomend if the webserver is on the same network as your unturned server you use the local ip url. Your url should be **http://127.0.0.1** or something like it not 127.0.0.1
Another thing i recomend is that you navigate to your unturned folder goto maps and the maps you use copy the map.png and rename it to the name of the map and place it in the .maps folder in your PHP. It should of create it when you ran your PHP server for the first time with the PHP files in the www folder.
To change the syncInterval which is how often it updates. Goto the config in your rocket for dynmap and change the syncInterval. The syncInterval is in milliseconds so 1000 is 1 second. Then you have to goto the www folder and then config folder and open config.dat in notepad. Change the interval to the same as the plugin. This i also where you disable or enable login and other features. To set up the login profiles goto the users.dat in the same folder.
 
This is a poor description but if your resourceful you should be able to pull it off.
If not good luck.
Once I get the player list working how I want to I plan on somehow adding a RCON window and maybe /spy functionality so dynmap can be more of a solid remote administration method than RCON by itself. Here is my current progress sheet/plans **[Here](https://trello.com/b/WPxWzPYK/dynmap-2)**.
Also I believe that display in chat in the config for the plugin is set to true. I would set this to false if i were you.
If you want to give suggestions comment on this plugin.
BTW i plan on making this into an adminstration console so that people can easily remotely adminstrate.
Another thing is you might want to turn login on so that random people cant use it to get an advantage in pvp scenarios.
 
Love my work? **[Consider Donating](https://www.paypal.me/Alec123445/5)**
Based off the work by LinhyCZ, and AnthoDingo info can be found below.
Developed by LinhyCZ, **http://linhy.cz**
Modified by AnthoDingo 
Modified by Alec123445