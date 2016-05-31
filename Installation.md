# Installation

So, you want to get started with CarbideTwitchBot? Follow this guide.

## Prerequisites
First off, you need to get Python. This bot is written in Python 3.5.1, so that's the version we're going to get.

 [Python.org download site](https://www.python.org/downloads/release/python-351/) 

Scroll down the page, and grab the "Windows x86 executable" installer. Run the installer and keep everything at defaults, except for checking the box that says "Add Python 3.5 to PATH"

![Screenshot of the Python installer.](http://i.imgur.com/fDd8C5F.png)

Now that we've got Python, you'll need to download the main script. Go back to the [main homepage of the project](http://github.com/Culturecoder/CarbideTwitchBot) and click the "Clone or Download" button. Then click "download ZIP"

![Download ZIP button.](http://i.imgur.com/vSsgJ5B.png)

Now unzip the file to a empty folder in your Documents (or wherever else you want to put it).

Right click on the Bot.py file and select Edit with IDLE, then Edit with IDLE 3.5 (32-bit)

![Edit with IDLE](http://i.imgur.com/0Xl2CBM.png)

Now, you'll be greeted with a load of code. We're only interested in the top part, that has the options we need to set.

![Options](http://i.imgur.com/ebhFwjW.png)

Change the CHANNEL to the channel that your bot will be in. (if your URL is twitch.tv/carbidenetworks, your channel would be #carbidenetworks)

Change the NICK to the username of your bot account. Oh, and make sure you've given it moderator permissions.

Change the PASS to the oAuth key of your bot account. (you can find that [here](http://twitchapps.com/tmi))

Change the APIKEY to your Steam web API key. (you can find that [here](https://steamcommunity.com/dev/apikey))

Change the STEAMID to your 64 Steam ID. (you can find that [here](http://steamid.co)) (oh, and your profile can't be private)

Hit Ctrl + S and then close IDLE. Now, double click on your Bot.py file and it should run!

![bot running](http://i.imgur.com/Cih0aQ3.png)

Now, test it by opening a game (I use TF2 to test) and then typing !ip into your Twitch chat. It should give you back your server IP!