---
name: tidy
description: Sort files into folders in a connected Google Drive, OneDrive or Dropbox - move them, rename them and make new folders - shown to the person as a plan first and done only after they say yes to it. No file is deleted. Use when asked to tidy, file away, rename or sort files into folders.
---

# Sort files into folders

1. Read the drives with `drives_list`. A drive whose changeFiles is false takes no change: tell the person they can allow changes for it at https://lumman.co/mcp/account/multi-drive, and stop there for that drive.
2. Find the files and the folders with `files_search`, in that drive alone. While an answer gives a nextPageToken, search again with it.
3. Show the plan before changing anything: each new folder, each file with where it goes, and each new name. Wait for the person's yes to that plan.
4. After the yes, make each new folder with `folders_create`, then move each file with `files_move` and rename it with `files_rename`, by the ids the search and the new folders gave.

A file moves only within its own drive. Where an answer's outcome is unknown, the provider never confirmed the change: search again before you try it a second time.

Answer with what was changed, each with its link where the answer gives one, and anything that was not done, with why.

Examples:

- "Make a folder called Invoices December in my Dropbox and move this month's invoices into it."
- "Rename the scanned receipts in my OneDrive by their date and shop."
- "File everything in my Dropbox root into folders by year."
