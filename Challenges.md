Problems faced during development :


* Telegram API Limits: Uploading hundreds of images simultaneously from a clustered ZIP file caused FloodWait errors. This was resolved by implementing a asyncio.sleep(0.3) delay between uploads.

* Clustering Constraints: Scikit-learn's AgglomerativeClustering throws an error if less than 2 images are provided. A safeguard had to be implemented to validate ZIP contents.

* Large File Handling: Default timeout settings were insufficient for transferring large video files or torrent bundles, requiring increased read_timeout and write_timeout parameters globally.

***



Limitations of the system : 


* Files larger than 2GB cannot be uploaded due to hard limits in the Telegram API.

* Machine learning inference is currently performed on the CPU, which may bottleneck if multiple users upload large ZIP files simultaneously.