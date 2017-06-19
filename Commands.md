* /rc
  * Allows player to switch between creative and default gamemodes
  * Permission:
    * rc.commands.main
  * Aliases:
    * defined in config.yml
* /rc reload
  * Reloads settings from config file _(to reload data from database, please restart the server)_
  * Permission:
    * rc.commands.reload
* /rc i-am-sure-i-want-to-delete-all-plugin-data-from-database
  * Deletes ALL tracking data from database. CANNOT UNDO. _(full restart is required for changes to take effect)_
  * Permission:
    * rc.commands.delete
* /rc convert cc
  * Converts old Creative Control block and entity data to RestrictedCreative plugin data _(be sure to edit "converter.cc" value accordingly before running this command; )_
  * Permission:
    * rc.commands.convert.cc