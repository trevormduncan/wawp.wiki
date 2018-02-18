## Join the test discord server
 https://discord.gg/JegZUYb

# Player Instructions
* Find your Steam64id from here https://steamid.co/
* Add yourself to the bot
```
!addme <Steam64id>
```
* Once added, popluate your steam games
```
!addsteamgames
```
* Compare what games you have in common
```
!compare <your_username> <another player> <another player>
```
* Who else plays?
```
!getplayers
```
* What games do they own?
```
!getgames <name|discordsnowflake|steamid>
```
* What if they haven't added their stem games yet? (2 parter)
```
!getinfo <name>
```
then
```
!addsteamgames <discordsnowflake>
```
* Search for tags?
```
!searchtag 4p
```
* Get all games? Leave off CSV to see JSON version
```
!getallgames csv
```
OR JSON
```
!getallgames
```
* Add new tags? You can space separate, or comma separate tags
```
!addtags <appid> tag1,tag2,tag3,tag4
```
* List all tags for a game? 
```
!gettags <appid>
```
* Delete tags? You can space separate, or comma separate tags
```
!deletetags <appid> tag1 tag2 tag3 tag4
```
* Play more non-steam games? Add your games from the !getallgames output
```
!iplay <appid>
```
* Update steam games for another player? Get their discordsnowflake through !getinfo
```
!seedgames <discordsnowflake>
```
* Changed nick and are missing games? Update your name!
```
!updatename
```
* Remove yourself from the database
```
!deleteme
```


# Troubleshooting
* Is the bot responding?
```
!ping
```
* Are arguments returning correctly
```
!debug TestArg1 TestArg2
```
* Google Cloud storage throws "Anonymous caller does not have storage.objects.get access to..."
This is normal on the first run, go back into cloud storage and share the files publicly from the checkbox

# Advanced

* Seed Database?
```
!seedgames
```
* See a game missing? Add it:
```
!addgame <appid> <name>
```
* Backup game database?
```
!backupgames
```
* Restore backup?
```
!restoregames
```
* Have wawp pretend to be a steam user with a large library
```
!pretendbot
```
* Remove wawp from player list
```
!unpretendbot
```