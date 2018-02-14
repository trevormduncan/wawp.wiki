# Player Instructions
1. Find your Steam64id from here https://steamid.co/
2. Add yourself to the bot
```
!addme <Steam64id>
```
3. Once added, popluate your steam games
```
!addsteamgames
```
4. Compare what games you have in common
```
!compare <your_username> <another player> <another player>
```
5. Who else plays?
```
!getplayers
```
. What games do they own?
```
!getgames <name|discordsnowflake|steamid>
```
. What if they haven't added their stem games yet? (2 parter)
```
!getinfo <name>
```
then
```
!addsteamgames <discordsnowflake>
```
. Search for tags?
```
!searchtag 4p
```
. Get all games? Leave off CSV to see JSON version
```
!getallgames csv
```
OR JSON
```
!getallgames
```
. Add new tags? You can space separate, or comma separate tags
```
!addtags <appid> tag1,tag2,tag3,tag4
```
. List all tags for a game? 
```
!gettags <appid>
```
. Delete tags? You can space separate, or comma separate tags
```
!deletetags <appid> tag1 tag2 tag3 tag4
```
. Play more non-steam games? Add your games from the !getallgames output
```
!iplay <appid>
```
. Update steam games for another player? Get their discordsnowflake through !getinfo
```
!seedgames <discordsnowflake>
```
. Changed nick and are missing games? Update your name!
```
!updatename
```
. Remove yourself from the database
```
!deleteme
```


# Troubleshooting
1. Is the bot repsponding?
```
!ping
```
2. Are arguments returning correctly
```
!debug TestArg1 TestArg2
```
3. Google Cloud storage throws "Anonymous caller does not have storage.objects.get access to..."
This is normal on the first run, go back into cloud storage and share the files publicly from the checkbox

# Advanced

1. Seed Database?
```
!seedgames
```
2. See a game missing? Add it:
```
!addgame <appid> <name>
```
3. Backup game database?
```
!backupgames
```
4. Restore backup?
```
!restoregames
```
5. Have wawp pretend to be a steam user with a large library
```
!pretendbot
```
6. Remove wawp from player list
```
!unpretendbot
```