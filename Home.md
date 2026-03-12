[work in progress]

# About Feats
This wiki page provides more in-depth information and how-tos about the application. See the Documentation page in the app for a general introduction.

## Database
The Feats database is stored locally on your computer in an OS-specific hidden User Data Directory. On MacOs this will be `/Users/<your username>/.feats/feats.db`. On Windows the path is: [....]

On the Settings page you can make a backup of the Feats database. The backup file includes 3 tables: `rides_table`, `routes_table` and `user_config`. The file name of the backup is `feats-backup-yyyy-mm-dd.sql` and is stored in the folder you have chosen when performing a backup (usually `Dowwnloads`). Note that the backup is currently limited to 10.000 records per table. 

Feats has no restore function, but you can easily do this manually - if ever necessary...

### Restoring a backup
An easy way of restoring a backup file is by using the multiplatform & free program [DB Browser for SQLite](https://sqlitebrowser.org)
* **IMPORTANT:** Make sure you have a valid SQL-file from a previous backup
* Open DB Browser for SQLite
* Click 'Open Database' and navigate to your database directory `./feats` (Attention: this folder is hidden and might be invisible due to your system settings)
* Select the database `feats.db`
* Delete `rides_table`, `routes_table` and `user_config` (right click > delete > yes)
* Select from the menu: File > Import > Database from SQL file
[to be continued]

## Adding data 
An important raison d’être of Feats is to give your almost forgotten, hard-to-access data from the past a new life. Importing old data can be cumbersome and time-consuming — editing and counting field separators requires determination. But once you’ve finished importing your previous achievements, it will be easy to add your new rides one at a time.

[to be continued] 

## Feats For Fun
The name "Feats" is a play on words, as it can refer to both "feats" as in achievements (completing rides and routes), and "fiets" which is the Dutch word for bicycle, pronounced similarly.


