# Apr 4 2023: 
[notes](https://civictechto.slack.com/archives/C04C6FPJDD4/p1680652980221999)
- DECISION: Google Drive folder naming: My Drive / TO bids now / [docid]
	- other fields (scrape timestamp, ID of host) are saved as metadata

# Mar 28 2023: 
[notes](https://civictechto.slack.com/archives/C04C6FPJDD4/p1680048452191059)
- DECISION: scraper will send data to database thru POST JSON file with the metadata from newly downloaded RFPs. Basic authentication is required. Data includes public URLs for all files.
- DECISION: scraper will save Ariba html to each call folder, unless it's identical to the previous one (in which case we delete it). It will also save XML chunk as a separate file in the folder, also only if it's different.
- DECISION: we call individual records "calls". Because it's the term the city uses.
- DECISION: the scraper runs weekly
- DECISION: we'll run the scraper, database and API on Azure, in a Docker container.
- DECISION: design documentation will live on github, on the wiki.
- DECISION: design proposals should be submitted as issues, since that offers a way for people to comment.

