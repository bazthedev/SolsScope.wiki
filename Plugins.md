# [UpdateChecker](https://github.com/bazthedev/SolsRNGBot/blob/main/plugins/update_checker.py)
## Description
Automatically checks for new updates of this software.
## Author
[bazthedev](https://github.com/bazthedev)
## Dependancies
```
discord==1.7.3
colorama
requests
```
## Settings
### __version__
The current version of this plugin
### auto_check
Automatically check for an update every hour
### latest_ver_msg
If enabled, says that you are running the latest version if a new one is not detected.
## Commands
### check_update
Manually check for a software update. This will tell you there is a new version or that you are already running the latest version.

# [Remote](https://github.com/bazthedev/SolsRNGBot/blob/main/plugins/remote.py)
## Description
A plugin to remotely control your device.
## Author
[bazthedev](https://github.com/bazthedev)
## Dependancies
```
discord==1.7.3
pyautogui
```
## Commands
### scr
Takes a screenshot of your entire desktop, including any attached monitors
### shutdown {time (seconds)}
Shuts down the device in the specified amount of seconds, then replies with the time that the device will be shutdown.
### cancel
Cancels any active shutdowns