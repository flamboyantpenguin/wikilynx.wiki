> [!IMPORTANT]  
> This wiki is still under development

# Welcome to wikiLYNX once again!👋 

wikiLYNX is a game browser for playing Wikipedia speed-runs. Wikipedia speed-run is the game of navigating through Wikipedia hyperlinks as fast as possible via the shortest path to reach a destination article. You can learn more about it in this [Wikipedia Article](https://en.wikipedia.org/wiki/Wikipedia:Wiki_Game). In a nutshell, you're tasked with navigating through the hyper links on a page to reach the designated article within a short time or within a path length. 

wikiLYNX is designed as a level-based system. This means each game is stored as a `level`. Each level consists of checkpoints. Your task is to navigate from the first checkpoint to the next one; clearing checkpoints incrementally. We have included some levels within the game and you can select and play them from the welcome screen. You can also create custom levels or play randomly generated levels.  

As of wikiLYNX 1.5.6, name of each level acts as a unique identifier for the level. This shall be changed in the upcoming version of wikiLYNX featuring multiplayer game sessions. 

# Basics ℹ️

In a nutshell, click on the `Select Level` button and double click on a level to select it. Then press `Enter` or click on `INIT!` to start the game. Enter your name on the line edit (`Who art thou?`) to register your name for Leaderboard. Leaving it empty registers the name as `Blondie`. You can click on the `Are you feeling lucky?` button to generate a random level on the go and play it. To learn more about other options, custom levels and more, read the following sections. 

## Welcome Dialog 

When you open wikiLYNX, you will be greeted by this dialog. This dialog is the Welcome Dialog. This is basically a "Main Menu" or a bridge to all other options, features and parts of the game.

### Play Tab

![WelcomeDialog](https://projects.dawn.org.in/wikilynx/.cfg/assets/WelcomeDialog.png)

- `Who art thou?`: Enter your name here before every game session. This name will be used for leaderboard. The leaderboard as of wikiLYNX 1.5.6 is stored locally on the system
- `Select Level`: Click here to open the level selector and double click on it to select it 
- `INIT!`: Starts the game. Make sure you have selected a level of your choice before you do this 
- `Are you feeling lucky?`: Click on this to random generate a level and play it instantly. Do note there is a small time lag for generation which is based on your network speed as well 
- `Refresh`: The button acts as a fail-safe refresh button to reload game data from disk

### GameSession

![GameWindow](https://projects.dawn.org.in/wikilynx/.cfg/assets/GameWindow.png)

### Settings Tab

![WelcomeDialog_SettingsTab](https://projects.dawn.org.in/wikilynx/.cfg/assets/WelcomeDialog_SettingsPage.png)

- `Allow external sites`: Allow sites outside wikipedia.org. By default if you access sites outside wikipedia.org, you will be redirected to the last checkpoint of the game session
- `Allow changing game window during game session`: By default if you minimize the app or use `Alt + Tab` combo to change windows, the app will close abruptly. This is something we introduced to encourage users to play the game fair
- `Enable keyboard`: By default the keyboard is disabled during a game session. Turn this on to enable keyboard. This is to encourage players to use the hyperlinks on the page instead. You may need to turn this on for accessibility support 
- `Edit Level`: Open the level editor to manage custom levels 
- `View Logs`: Open the logs directory. Learn how logs are stored in the [Logs section](https://github.com/flamboyantpenguin/wikilynx/wiki/Game-%7C-Gameplay#manage-logs-)
- `Clear Logs`: Clear all logs. This won't delete game data

## Others

- `News`: Learn latest news and updates about the game 
- `Stats`: View Leaderboard
- `Status Overview`: Click on the icon next to the status (Online, Offline etc) to view more info about game connectivity, version etc
- `About`: View game info, credits and license

# Gameplay Settings ⚙️ 

# Adding/Editing Custom Levels ➕ 

## Level Editor ✏️ 

![LevelEditor](https://projects.dawn.org.in/wikilynx/.cfg/assets/LevelEditorDialog.png)

## Downloading Levels ⬇️

![DownloadLevelDialog](https://projects.dawn.org.in/wikilynx/.cfg/assets/DownloadLevelDialog.png)

We have made some more levels and stored them in [DAWN Archives](https://archive.dawn.org.in). You can download these external levels via this dialog. Levels promoted in GitHub discussions would be uploaded here as well, making it available to all wikiLYNX users. 

To download a level, click on the small download button near each levels. You can delete them after downloading by clicking on the `Delete` icon (the download icon changes to delete after you download a level). 

## Importing/Exporting Levels 💾 

All custom levels in the game can be exported as a `json` file. Click on the `Export` button and select a folder to save all the levels as `json` in the selected folder. 

To import levels, click on `Import` and select a `json` file to import levels from the selected file. 

## Generate Random Levels ⭐ 

# Manage Logs 📁 

Each game session stored logs in a folder named `.wikilynx/logs/instanceYYYYMMDDSSHHMMSS`. Each instance directory consists of a report and game browser history. Though this doesn't consume much of your disk space, you can delete them by clicking on the `Clear Logs` button in Settings Tab. 

To view this directory, click on `Show Logs` button. 

# Settings File 📃 

# About :information_source: 

![AboutDialog](https://projects.dawn.org.in/wikilynx/.cfg/assets/AboutDialog.png)