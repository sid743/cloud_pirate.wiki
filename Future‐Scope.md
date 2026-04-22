Possible improvements : 


* Implement an asynchronous task queue (like Celery) to handle multiple heavy ML and torrent tasks concurrently without blocking the main event loop.

* Migrate the database from SQLite to PostgreSQL for better concurrency support.

***


Extensions : 


* Integrate OCR (Optical Character Recognition) using Tesseract so uploaded documents and screenshots become text-searchable within the bot.