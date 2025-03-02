# Video Guide
https://youtu.be/AKva_0biJuk
# Downloading the bot code
1. Download the [latest release](https://github.com/bazthedev/SolsRNGBot/releases/latest)
2. Install the requirements by running `py -m pip install -r requirements.txt`. To install requirements, open the folder where the macro code is stored. Then click the search bar at the top of file explorer and copy the path. It should look something like C:\Users\YOURNAME\Downloads\SolsRNGBot. Now type "cmd" into the windows search bar and run it. Type cd and then paste your path, by right clicking on the cmd window. Now you can paste this `py -m pip install -r requirements.txt` into the window and it should install the code needed for the macro to run! You cannot skip this step as the macro depends on these scripts.
3. Run the main.py file
# Creating a bot user
4. Go to the [Discord Developer Portal](https://discord.dev/), click on the applications tab and create a new application.
5. Give your application a name and then head over to the bot tab. Once here, press the "Reset Token" button and copy the new string of text.
6. Edit the newly created `settings.json` file and paste your discord bot token in the "TOKEN" key.
7. Now go back to your application settings and go to the OAuth2 tab.
8. As this bot is designed for one person, you should uncheck Public Client.
9.  In the OAuth2 URL Generator, check `bot` then scroll down. \
![image](https://github.com/user-attachments/assets/6b54051e-fa97-45e6-b59b-da2f3e4bd016)
10. As of version 1.1.2, these are the only permissions that the bot requires:\
![image](https://github.com/user-attachments/assets/86f2c55f-869a-4829-b26c-987ffeadd6f5)
11. Now select guild install and copy the generated link and paste it into a new browser tab.
12. Choose the server you want the bot to join and then press add to server.
# Quickly changing the bot settings
13. Go back to where the bot code has been downloaded to and run the main.py file again.
14. Run the set_log_channel command in the channel you want the bot to automatically post in.
15. Run the set_mention command to get the bot to ping you if the setting is on.
16. You can customize the settings by editing the `settings.json` file or by using some of the built in commands.