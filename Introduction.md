Background of the project : 

Cloud Pirate was developed to bypass standard cloud storage limitations by exploiting Telegram's generous file-sharing limits (up to 2GB per file) within supergroups.


***

Motivation : 

The goal is to create a centralized, zero-cost, highly capable digital hub that not only stores files but actively processes them (such as downloading torrents directly to the cloud or sorting unstructured photo dumps).

***


Existing system & Limitations : 

Existing systems include traditional cloud drives (Google Drive, Dropbox) which have strict free-tier quotas, or standard "Saved Messages" in Telegram, which becomes a chaotic, unsearchable chronological feed with no categorization.

***


Proposed solution : 

A Python-based Telegram bot that acts as a middleware orchestrator. It intercepts user uploads, organizes them into isolated forum topics in a private supergroup, and provides unique access hashes.