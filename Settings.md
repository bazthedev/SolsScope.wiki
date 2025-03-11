Last updated for version 1.1.8
# TOKEN
This setting contains the token for your bot. If this is empty, the bot will not run. For help getting your bot TOKEN, please read [installing the bot](https://github.com/bazthedev/SolsRNGBot/wiki/Installing-the-bot)
# __version__
This contains the current version of the bot. This changes when you update to match the version, and you are warned when this is greater than the version of the actual script.
# log_channel_id
The ID for the channel that the bot posts logs in. You can use the `set_log_channel` command in a channel to update the channel that the bot sends messages to.
# skip_dl
If this is true, then the latest auras data will not be downloaded, meaning that if a new version of Sol's RNG is released, you will not detect any new or updated auras.
# mention
You can toggle this if you do or do not want the bot to ping you on an aura or merchant detection
# mention_id
The ID for the user to mention (likely you). To change this, use the `set_mention` command. It is recommended you do this when you first install the bot.
# minimum_roll
The minimum rarity of an aura for it to be sent to the log channel. Anything below this value will be discarded and not sent.
# minimum_ping
The minimum rarity of an aura for you to be pinged when a message is sent to the log channel. Anything below this value will be sent as a regular message.
# reset_aura
When an aura is detected, the reset aura will be equipped to prevent it from accidentally being overwritten. If this is left blank, then the new aura will remain equipped. This setting will automatically be made blank if you are using Auto Craft mode.
# merchant_detection
Toggles whether or not you want to detect the spawning of merchants. This must be false if you are using Auto Craft mode.
# send_mari
If a Mari is detected, choose to send a message saying this.
# ping_mari
If a Mari is detected, you will be pinged.
# send_jester
If a Jester is detected, choose to send a message saying this.
# ping_jester
If a Jester is detected, you will be pinged.
# auto_purchase_items
Contains the items that you automatically want to purchase from a merchant. This will continue to receive changes until automatic item purchasing is implemented and working.
# auto_craft_mode
If this is true, the bot will activate Auto Craft mode. This will only activate if merchant_detection is false. The bot will not start the automatic kick prevention if this is on due to it already clicking the screen, and merchant detection is not allowed to run during this mode.
# auto_craft_item
The item(s) that you wish to craft during Auto Craft mode. This can have multiple items set as true. More items will be added when Sol's RNG add more potions that are worth auto crafting.
# skip_auto_mode_warning
Toggles the warning that shows at the start if Auto Craft mode is on.
# glitch_detector
Set this to true to enable Glitch Biome detection and notification.
# ping_on_glitch
Will ping you if the biome is detected.
# pop_in_glitch
If you want to use items when inside a Glitch biome.
# auto_use_items_in_glitch
Items that you want to use and the amount when inside a Glitch biome.
# dreamspace_detector
Set this to true to enable Dreamspace Biome detection and notification.
# ping_on_dreamspace
Will ping you if the biome is detected.
# pop_in_dreamspace
If you want to use items when inside a Dreamspace biome.
# auto_use_items_in_dreamspace
Items that you want to use and the amount when inside a Dreamspace biome.
# auto_biome_randomizer
Toggles the automatic use of the biome randomizer. This happens every 35 minutes.
# auto_strange_controller
Toggles the automatic use of the strange controller. This happens every 20 minutes.
# global_wait_time
Changes the delay between performing actions. If you have a fast PC, then keep this value low, but if you have a slow PC, then raise it.
# edit_settings_mode
If this is enabled, the bot will open the settings.json file for editing when next run.
# failsafe_key
The keys needed to be pressed to force stop the macro. This defaults to Ctrl and E, but can be change as long as it uses the key+key format.
# ps_server_link
The link to join your private server. This currently does nothing, but is planned to be used for a glitch sniper.
# legacy_aura_detection
Use the original aura detection that uses specified colours. This is less accurate compared to the new aura detection, especially for global auras. The new version does not need a cutscene to detect the aura but it does need the rolled aura to be equipped for it to be detected.