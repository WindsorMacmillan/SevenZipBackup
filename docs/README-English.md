<img width="2100" height="900" alt="封面图" src="https://github.com/user-attachments/assets/556e5049-7ffe-4e7d-86ff-cc5656de7543" />

[中文](/README.md)|English

# SevenZipBackup

The very first 7-zip backup plugin for Minecraft server.  

Minecraft world files are numerous and fragmented, making them ideal for solid compression.  
Inspired and reconstructed by [DriveBackupV2](https://github.com/MaxMaeder/DriveBackupV2).  

## What is this? 
Hard drive died? Server hosting provider stopped? Accidentally deleted?  
SevenZipBackup is a plugin that aims to provide an extra layer of security to your data by backing it up remotely.  
Take care of your server data and be well!   

## Features
<img width="699" height="462" alt="7zbackup" src="https://github.com/user-attachments/assets/c6e9846d-b86e-46ef-ba12-622180007163" />  
  
- Saving up to 50% of your drive space using 7z archive with LZMA2!  
- Async backup creation, create multiple backups at the same time!  
- You can also upload backups to Google Drive, OneDrive, Dropbox, (S)FTP server or S3 compatible api.  
- Backup any files or folders for your Minecraft server.  
- Automatically purges backups locally and remotely according to a specified amount.  
- Fully configurable backup interval and custom schedule.  

## Requirements
### General Requirements

- **Java 21 or higher** (the plugin is compiled to Java 21 bytecode; older JVMs cannot load it)

### Platform Specific Requirements

- **Paper 1.20.5 or higher**, or a Folia-based server (e.g. Luminol) 1.20.5 or higher
- Adventure 4.17+ bundled with the server (all Paper 1.20.5+ builds qualify)

> Why older versions are no longer supported: the plugin uses Paper/Folia's
> regionised scheduler APIs (`getAsyncScheduler`, `getGlobalRegionScheduler`,
> `getRegionScheduler`) to dispatch work onto the correct thread under Folia,
> and adapts world saving and BossBar updates to run on region threads. These
> APIs only stabilised in the 1.20 line, and combined with the Java 21
> requirement the practical minimum is 1.20.5.
>
> Spigot / Purpur and other non-Paper forks are not supported: the plugin
> depends on Paper-specific scheduler APIs.

## Basic Setup
Download the plugin and copy it to the `plugins` folder on your server.  
Restart your server.  
Edit your `config.yml` in `plugins/SevenZipBackup` folder and reload plugin.  

### Local

Change `local-keep-count` in the `config.yml` to set the number of backups to keep locally. Set to `-1` to keep an unlimited number of backups locally.
Once you have completed the above instructions, backups will run automatically every hour by default.  

### Google Drive
Simply run `/7zbackup linkaccount googledrive` and follow the on-screen instructions.  

### OneDrive
Simply run `/7zbackup linkaccount onedrive` and follow the on-screen instructions.  

### Dropbox

Dropbox doesn't support device code authorization, and the plugin's original authorization relay is no longer available. You'll need to get a refresh token manually.

1. Open the [Dropbox App Console](https://www.dropbox.com/developers/apps) and create an app or select an existing one.
2. On the **Permissions** tab, select `files.content.write` and `files.content.read`, then click **Submit**.
3. On the **Settings** tab, note your **App key** and **App secret**.
4. Replace `<APP_KEY>` in the following URL with your app key, then open it in your browser and authorize the app.

   `https://www.dropbox.com/oauth2/authorize?client_id=<APP_KEY>&token_access_type=offline&response_type=code`

5. Copy the authorization code Dropbox displays. Replace the placeholders below with the code, app key, and app secret, then run the command to obtain a refresh token.

   ```bash
   curl https://api.dropboxapi.com/oauth2/token \
     -d 'code=<AUTHORIZATION_CODE>' -d 'grant_type=authorization_code' \
     -d 'client_id=<APP_KEY>' -d 'client_secret=<APP_SECRET>'
   ```

6. Save the `refresh_token` from the response in `plugins/SevenZipBackup/DropboxCredential.json`.

   ```json
   { "refresh_token": "<REFRESH_TOKEN>" }
   ```

7. In `config.yml`, enable Dropbox and enter your app key and secret.

   ```yaml
   dropbox:
     enabled: true
     client-id: "<APP_KEY>"
     client-secret: "<APP_SECRET>"
   ```

8. Run `/7zbackup reloadconfig`, then `/7zbackup test dropbox` to verify the connection.

> Each `refresh_token` is tied to the app that issued it. In step 7, you **must** use the `client-id` and `client-secret` for that same app.
> If you leave both fields blank, the plugin falls back to the original author's built-in credentials. These only work with tokens issued for the author's app.

## Advanced Setup 
<img width="576" height="310" alt="level-time-size" src="https://github.com/user-attachments/assets/3f1e0ab5-2671-437b-b2ec-7eb679e4887e" />



## Privacy Policy
Since we need to access your Google Drive and/or OneDrive data to back up your world, we are required to provide a Privacy Policy.
All the data this plugin uploads and downloads or otherwise accessed from your Google Drive and/or OneDrive stays on your Minecraft server, so we never have access to it.
This plugin physically cannot access any data in your Google Drive and/or OneDrive that is not related to backing up your Minecraft server.
But don't take our word for it, all of this plugin's source code is available here!  
