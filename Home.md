# About Feats
This wiki page provides more in-depth information and how-tos about the application. See the Documentation page in the app for a general introduction.

## Installation
Go to the [Feats Landing Page](https://featsapp.cc) to install the app or, the more nerdy way, grab it from the [GitHub Releases Page](https://github.com/robvans66/feats/releases). When updating Feats to a newer version, just follow the installation instructions. Updating the app does not affect the database with your rides and routes.

### macOS
The `Feats-x.y.z-arm64.dmg` file is the macOS installer. This release is signed and verified (notarized) by Apple. Simply double click on it and follow the instructions.  

Apple Silicon only — This version requires a Mac with an Apple M-series chip (M1 or later). If your Mac was made before late 2020, it likely has an Intel processor and this download will not run on it.

Not sure which chip you have? Click the menu → About This Mac and look for "Apple M1" (or M2, M3, etc.) under the chip or processor line.

### Windows
The `Feats.Setup.x.y.z.exe` is the Windows installer. This release is not code-signed. Windows may display a SmartScreen or antivirus warning when you download or run it.

When you see "Windows protected your PC" (SmartScreen):

* Click **More info** (the small link under the warning message)
* A Run anyway button will appear — click it
* The app will launch normally

If Windows blocked the file before you could even run it:

* Find the downloaded file (usually in your Downloads folder)
* Right-click it and choose **Properties**
* At the bottom of the General tab, look for a message that says "This file came from another computer…"
* Check the Unblock checkbox next to it
* Click **OK**, then run the installer again

Why does this happen?

Windows flags apps that don't have a digital signature (a paid certificate that identifies the publisher). The app isn't necessarily dangerous — it just hasn't been verified by Microsoft's system. You're telling Windows you trust it and want to run it anyway.

## Database
The Feats database is stored locally on your computer in an OS-specific User Data Directory. In the status bar of the app you can find the exact location. On macOS this will likely be `/Users/<your username>/Library/Application Support/Feats/feats.db`. Depending on your system settings, the folder could be hidden and invisible.

On the Settings page you can make a backup of the Feats database. The backup file includes 3 tables: `rides_table`, `routes_table` and `user_config`. The file name of the backup is `feats-backup-yyyy-mm-dd.sql` and is stored in the folder you have chosen when performing a backup (usually `Dowwnloads`). Note that the backup is currently limited to 10.000 records per table. 

Feats has no restore function, but you can easily do this manually.

### Restoring a backup
An easy way of restoring a backup file is by using the multiplatform & free program [DB Browser for SQLite](https://sqlitebrowser.org)
* **IMPORTANT:** Make sure you have a valid SQL-file from a previous backup
* Open DB Browser for SQLite
* Click 'Open Database' and navigate to your database directory
* Select the database `feats.db`

<img width="1136" height="618" alt="DB Browser Select Database" src="https://github.com/user-attachments/assets/28fc7d7d-f0d1-4400-896c-097bea0f3431" />

* Delete `rides_table`, `routes_table` and `user_config` (right click: Delete Table > Yes)
* Select from the menu: File > Import > Database from SQL file...
* In the File Select Dialog, select the SQL backup file you want to restore.
* The following Dialog Box will appear

<img width="488" height="255" alt="Dialog Box Restore" src="https://github.com/user-attachments/assets/4d2bd73b-1bad-4e0e-b8fa-48353481dae1" />

* Click 'No'
* Click 'Write Changes' in the menu bar.  
* Done. Your database is restored.

## Adding data 
An important raison d’être :nerd_face: of Feats is to give your almost forgotten, hard-to-access data from the past a new life. Importing old data can be cumbersome and time-consuming — editing and counting field separators requires determination. But once you’ve finished importing your previous achievements, it will be easy to add your new rides one at a time.

You can add existing data to Feats by importing a CSV file into one of the tables. The format of the CSV file must **exactly** match the format of the table you want to add the data to. There are two tables: the `rides_table` and the `routes_table`. It is recommended to use the table name for the CSV file, like: `rides_table.csv` or `rides_table.csv`.

Use a plain text editor like TextEdit (MacOS), Notepad (Windows) or [Sublime Text](https://www.sublimetext.com) (multi platform) to make changes to your CSV file.

### Format of the rides table
The header of the CSV file for importing data into the rides table has the following format:

`id;date;description;distance;average;grade;bike;reference;link;notes`

The following fields are compulsory and must be filled in:
* date [TEXT: yyyy-mm-dd]
* description [TEXT]
* distance [REAL: dd[d].d]
* bike [TEXT]

**IMPORTANT**: Make sure the first column (id) is empty. DB Browser will add the id's automatically.

Below is a (very simple) example of a CSV file for importing existing rides. It is based on the sample data, generated on first installation of Feats:

```
id;date;description;distance;average;grade;bike;reference;link;notes
;2026-01-01;Ride 1;77.6;29.0;6.9;Santos;;;
;2025-02-04;Ride 2;77.5;25.9;7.6;Rimonta;;;
;2024-03-07;Ride 3;96.9;28.7;2.6;Santos;;;
;2023-04-10;Ride 4;30.9;29.5;2.6;Rimonta;;;Nice ride
;2026-05-13;Ride 5;58.6;23.8;6.2;Santos;https://example.com/ride/5;Link;
;2025-06-16;Ride 6;59.0;20.2;0.1;Rimonta;;;Nice ride
;2024-07-19;Ride 7;78.0;21.3;11.9;Santos;https://example.com/ride/7;Link;
;2023-08-22;Ride 8;99.9;27.6;2.7;Rimonta;;;
;2026-09-25;Ride 9;60.6;27.0;4.9;Santos;https://example.com/ride/9;Link;
;2025-10-01;Ride 10;84.6;23.8;7.2;Rimonta;;;
```

Note that every line starts with a semicolon because the id field must be empty.

### Importing the rides table
Importing a CSV file will **add** the data in your file to the existing table with the same name as the CSV file. If the name of your CSV file does not match the name of the table, you have to adjust it in the import dialog box, otherwise a new, separate table will be created (which is usually not what you want).

* Open DB Browser for SQLite
* Click 'Open Database' and navigate to your database directory
* Select the database `feats.db`
* Select from the menu: File > Import > Table from CSV file...
* Select the CSV file and click 'Open'
* The 'Import CSV file' window appears
* Make sure the 'Table name' corresponds with the Feats table name you want use

<img width="900" height="857" alt="screenshot-table-import" src="https://github.com/user-attachments/assets/191c5ebc-506d-41ad-86b6-4bbfa69412ef" />

* Click 'OK'

A Popup with the following message will appear:

'There is already a table named 'rides_table'. Do you want to import the dat into it?'

* Click 'Yes to All'
* Click 'Write Changes' in the menu bar.  
* Done!

### Format of the routes table
The header of the CSV file for importing data into the routes table has the following format:

`id;description;distance;grade;start;destination;surface;reference;link;notes'

The following fields are compulsory and must be filled in:
* description [TEXT]
* distance [REAL: dd[d].d]
* start [TEXT]
* destination [TEXT]
* surface [TEXT]

Formatting and importing additional routes follows the same rules as importing rides.


### Bonus: adding a lot of sample data to play with
When you start the application for the first time, it will create a new database and populate it with sample data — about 20 rides and 20 routes. Feats becomes much more interesting once you’ve collected more data, especially on the statistics pages. If you want more data to play with you can download the file '1000_sample_rides.csv' form the `./sample-data` folder of the repository and add them to your database. See the instruction for adding data in this wiki. (Make sure you change 'Table name' in the 'Import CSV file' dialog to 'rides_table' before you hit 'OK'.)


## Feats For Fun
The name "Feats" is a play on words, as it can refer to both "feats" as in achievements (completing rides), and "fiets" which is the Dutch word for bicycle, pronounced similarly.


