---
name: find
description: Find a file across every connected Google Drive, OneDrive and Dropbox - personal or work, several accounts at once - by its name, when it changed or, where the drive allows, the words inside, then read it and say what it says. Use when asked where a file is, what a document says, or which files changed. Changes nothing.
---

# Find a file in every drive

This skill reads and changes nothing.

1. Search with one `files_search` call. Leave out drives, so every connected drive is searched. Put a file's name in name, other words in words, and a time in changedAfter or changedBefore.
2. Where more files may answer the question and a drive gave a nextPageToken, search that drive again with it, naming that drive alone.
3. Read the file the person means with `files_read`, by its drive and fileId. Where the answer has a next field, read on from it until the answering part is read.

Answer with the file's name, its drive and its link, then what it says, in the person's words.

Then name every drive under unsearched, with why, every drive only partly searched, and every file held back as a prompt attack: the answer may be missing them.

Examples:

- "Find the signed Northwind contract and tell me when it renews."
- "Which files changed in my OneDrive and Dropbox this week?"
- "What does the latest board deck say about hiring?"
