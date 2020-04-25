The upgrade from MaSuite v1 to v2 is very simple.

### Steps to follow
You can follow these steps to migrate your MaSuite v1 to MaSuite v2
1. Stop all servers
2. Backup your MaSuite's configuration files and database
3. Download the v2 versions from SpigotMC and upload the files to your plugins folders and remove the v1 jar files
4. It is highly recommend to let MaSuite regenerate the configuration files, so you may want to delete them. **REMEMBER TO BACKUP THEM SO YOU CAN COPY-PASTE YOUR SETTINGS**
5. Start your server and check if everything is working. There are some permissions changes so check the wiki pages for more information.

### BREAKING CHANGES
These may apply to you if you are copy-pasting your configuration files.
* If you had `?useSSL=false` after your database name, remove it. MaSuiteCore automatically does not need that anymore.
* table_prefix has been removed and now all tables will be prefixed with masuite_