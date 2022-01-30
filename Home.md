# Public Bot and Support Server!

<a href="https://discord.gg/milrato"><img src="https://discord.com/api/guilds/773668217163218944/widget.png?style=banner2"></a>
 
[**Invite the Public Version of this Bot**](https://milrato.milrato.dev) So you don't need to host it by yourself or [join my discord Server](https://discord.gg/milrato) to get a custom hosted Bot for you!


# Important notes and thank ❤️
First of all, thanks for using this Source Code, it was and is a ton of work to create and maintain it!
That's why I'm asking everyone to [**donate a little bit of money**](https://donate.milrato.dev) or if that's not possible, then join my [Discord Server](https://discord.gg/milrato)!

# FAQ

> In here you may find a Problem, or issue from of your Bot, to be able to fix it without asking for help!
> Read it first before you open a issue

## 📥 Problems during the **__Installation__**
<details>
  <summary>Click to view Possible Solutions and Problems - Scenarios!</summary>
  
  
### Having Problems at `npm install` especially `npm install enmap`? 

Check out the [INSTALLATION GUIDE](https://enmap.evie.dev/install/) pre-requirements of enmap!

> That's why you need python


### You can't install because u get something like this:

<img src="https://imgur.com/CyzQvU5.png" style="width:30%;" />

**POSSIBLE SOLUTIONS:**

* Make sure to have nodejs installed __correctly!__ [Check this Tutorial Video](https://www.youtube.com/watch?v=ugMq1GvSUPE) on how to install **nodejs** Right! (Don't forget to ticket "Install essentials")

* Don't forget to install [python](https://python.org)

* Clear Cache and retry: `npm cache clean --force`

* delete `node_modules` and do this: `npm i --python=python2.7 --save` / `npm i --save`


</details>

## 💾 Problems during the **__Starting-Process__** (node-reconnecting etc.)
<details>
  <summary>Click to view Possible Solutions and Problems - Scenarios!</summary>
  
### Getting this Error? 
<img src="https://imgur.com/mZKrUYJ.png">

  *To have your Bot able to play music, you need to connect it to a lavalink Station!*
  *There are many public ones out there for example lavalink.eu*
  An example for a public configuration will be listed down below
   
  1. Make sure `Java 11` is installed on your System!
     * [Click here for a Download for **Linux**](https://github.com/Tomato6966/Debian-Cheat-Sheet-Setup/wiki/3.5.2-java-11)
     * [Click here for a Download for **Windows**](https://downloads.milrato.eu/windows/java/jdk-11.0.11.exe) ​
  2. Download [Lavalink.jar](https://github.com/freyacodes/Lavalink/releases/download/3.4/Lavalink.jar)
     * here is a direct link: https://github.com/freyacodes/Lavalink/releases/download/3.4/Lavalink.jar
     * if you are on linux do this: `wget https://github.com/freyacodes/Lavalink/releases/download/3.4/Lavalink.jar` (prep: `apt-get install -y wget`)
  3. Download [application.yml](https://cdn.discordapp.com/attachments/734517910025928765/934084553751015475/application.yml)
     * Download my example, it's the configuration for the lavalink.jar file!
  4. Now put application.yml and Lavalink.jar in the same folder and start it
     * To start lavalink type: `java -jar Lavalink.jar`
     * Make sure to keep your terminal Open!
     * If you want to use something like `npm i -g pm2` to host it without keeping your terminal open type: `pm2 start java -- -jar Lavalink.jar`
  5. The settings like **password** in application.yml and **port** must be provided in the `botconfig/config.json` of the Bot
     * If you used the default settings, than no adjust ments are needed and it should look like this: 
     ```json
     {
        "clientsettings": {
            "nodes": [
                {
                    "host": "localhost",
                    "port": 2333,
                    "password": "youshallnotpass"
                }
            ]
        }
     }
     ```
  6. You don't want to host your own Lavalink?
     * then use something like this: 
     ```json
     {
        "clientsettings": {
            "nodes": [
                {
                    "host": "node01.lavalink.eu",
                    "port": 2333,
                    "password": "Raccoon"
                }
            ]
        }
     }
     ```
</details>

## 🎶 Music/Audio/Sound(-Board) Problems
<details>
  <summary>Click to view Possible Solutions and Problems - Scenarios!</summary>

### Getting this Error?
<img src="https://imgur.com/ot3uRfG.png">

Install [ffmpeg](https://ffmpeg.org) or execute the following Command and restart the bot!
```
npm i ffmpeg-static
```
</details>


## **None of those could help?**
> Then make sure to open an [ISSUE](https://github.com/Tomato6966/Multipurpose-discord-bot/issues/new/choose) and list all DETAILS below!