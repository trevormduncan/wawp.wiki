## PreReq
Create a GCP account and go to the dashboard. Instructions assume free account, given it covers deploying in GCP. It is possible to only have a free account (not enabled billing) and generate a bucket. This will work with just a bucket.

1. https://console.cloud.google.com/home/dashboard
2. On the top menu, click the drop down on My Project and select the + sign
     * Create a new project and switch to it
3. Navigate to the main menu, then to API & Services => Library
     1. Search for "Google Cloud Storage" & Select it
     2. Click Manage and Create Credentials
     3. Select "Google Cloud Storage JSON API"
    
            i. "No, I'm not using them"
            ii. Click on "What credentials do I need"
     4. Give the Service Account and name and assign 'Project' => 'Owner' as the permission
     5. Click continue and save the file
     6. Resave this file in your project directory as 'serviceAccountKey.json'
4. Select 'Storage' from the main menu, then transfer
	1. Select 'Google Cloud Storage Bucket' and hit browse
	2. Select the folder icon with the + sign
	3. Name your bucket, leave it Multi-Regional
   OR
	1. Browse to bigtables/Datastore => Entities, you just need a bucket to be created
   OR
        1. If you enabled payment, hit create new bucket

5. Once a bucket shows under Menu=>Storage=>Browse, assign the value to gcpstorageBucket in config.json
	e.g. staging.coral-sanctuary-xxxxx.appspot.com 


Obtain Steam API Key
1. Go here https://steamcommunity.com/dev/apikey
	1. Setup a key and assign it to steamapikey in config.json


Obtain Discord API Bot Token
1. Go to https://discordapp.com/developers/applications/me
	a. Create a new app and bot user
	b. Assign the bot Token value to discordapikey in config.json




# Once finished, clone repository and install node modules

```
git clone https://github.com/sliptripfall/wawp.git .
cd wawp
npm install
```

## Prep Env
Copy template files, you should already have the details from the steps above
```
cp config.json.example config.json
cp serviceAccountKey.json.example serviceAccountKey.json
```

## Run bot
Just start the script and it will take off
```
npm start
```

# Deploying in Google App Engine

Go to App Engine, and start a Node.JS project - continue with your project.

1. Open the cloud console
2. git clone https://github.com/sliptripfall/wawp.git
3. Clone and fill out config.json and serviceAccountKey.json
4. Install dependencies through npm install
5. Start the bot with npm start