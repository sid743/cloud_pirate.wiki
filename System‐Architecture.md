

Explanation of architecture :

The user interacts solely with the Bot interface. The bot utilizes SQLite to map users to specific Topic IDs in a hidden Supergroup. When a file is sent, the bot forwards it to the mapped Topic and stores the resulting file_id in the database.


***

Modules/components description : 


* Main Router (bot.py): Handles incoming updates, manages the start menu, and routes files.

* Torrent Engine (pirate.py): Interfaces with APIBay for queries and spawns asynchronous aria2c subprocesses for magnet links.

* Vision Engine (photo_handler.py): Extracts .zip files, runs images through MobileNetV2 to extract 1280-dimensional feature vectors, and clusters them using Ward linkage.