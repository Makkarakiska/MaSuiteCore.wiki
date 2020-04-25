The upgrade from MaSuiteCore v1 to v2 is very simple.

### Steps to follow
1. Stop all servers
2. Backup your MaSuite's configuration files and database
3. Download the v2 versions from SpigotMC and upload the files to your plugins folders and remove the v1 jar files
4. It is highly recommend to let MaSuite regenerate the configuration files, so you may want to delete them. **REMEMBER TO BACKUP THEM SO YOU CAN COPY-PASTE YOUR SETTINGS**
5. Start your server and check if everything is working.

### BREAKING CHANGES
* If you had `?useSSL=false` after your database name, remove it. MaSuiteCore automatically does not need that anymore.
* table_prefix has been removed and now all tables will be prefixed with masuite_