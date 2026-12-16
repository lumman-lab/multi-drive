# Multi Drive

Every Google Drive™, OneDrive and Dropbox account in one MCP: find, read, move and rename files.

Multi Drive is a remote MCP server run by Lumman Ltd. It puts every Google Drive, OneDrive and Dropbox you connect, personal or work, behind one connector. An AI client searches all of them in one call and reads Word, Excel, PowerPoint and PDF files and Google Docs, Sheets and Slides. It moves, renames and sorts files into folders, and edits the words of a Google Doc. A work account's SharePoint files come with its OneDrive.

This repository holds what clients install: the manifests for Claude Code, Cursor, Gemini CLI and Antigravity, and two skills. The server itself is not in it.

## Before you start

You need a Lumman account with at least one drive connected - in the window your AI client opens when it first connects, or at https://lumman.co/mcp/account/multi-drive. A work OneDrive may need its admin's approval. Each drive has its own Change files checkbox on the same page: while it is off, no client can change anything in that drive.

## Add it to your client

### Claude

On https://lumman.co/mcp/multi-drive, press Add to Claude: it opens Claude's Add custom connector form with Multi Drive's name and address, https://drive.lumman.co/mcp, filled in. Press Continue, then Confirm and add, then Connect, and add your drives on lumman.co.

### Claude Code

```
/plugin marketplace add lumman-lab/multi-drive
/plugin install multi-drive@multi-drive
```

The plugin adds the connector at https://drive.lumman.co/mcp and the two skills below. The first time a skill reaches the connector, Claude Code asks you to sign in; if it does not, run `/mcp` and choose the multi-drive server.

### Cursor

Add the connector to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "multi-drive": { "url": "https://drive.lumman.co/mcp" }
  }
}
```

### VS Code

Run `MCP: Add Server`, choose `HTTP`, paste `https://drive.lumman.co/mcp` and name it `multi-drive`. Or add it to your user `mcp.json`:

```json
{
  "servers": {
    "multi-drive": { "type": "http", "url": "https://drive.lumman.co/mcp" }
  }
}
```

### Gemini CLI

```
gemini extensions install https://github.com/lumman-lab/multi-drive
```

The extension adds the connector at https://drive.lumman.co/mcp and the two skills below. Its first call opens Lumman's sign-in in your browser; `/mcp auth multi-drive` opens it again.

### Antigravity

```
agy plugin install https://github.com/lumman-lab/multi-drive
```

The plugin adds the connector at https://drive.lumman.co/mcp and the two skills below, for the Antigravity CLI, app and IDE alike. To sign in, run `/mcp` in the CLI, open `multi-drive_multi-drive` and choose Authenticate, or in the app or IDE press Authenticate next to it under Agent settings, Customizations; approve on the Lumman page that opens, then paste the code Antigravity's page shows back into Antigravity.

### ChatGPT

In ChatGPT, open Plugins, press + and choose Add custom MCP server. Paste https://drive.lumman.co/mcp, choose OAuth, then approve on the Lumman page that opens.

### Any other client

Add a remote MCP server at `https://drive.lumman.co/mcp`: Streamable HTTP, OAuth 2.1 with dynamic client registration. No key or client id is needed.

## Signing in

The connector answers a client's first call with where to sign in. The client registers itself with Lumman's authorisation server and opens a Lumman page that names it: sign in, add a drive if none is connected, and approve. Every client you approve is listed under AI apps at https://lumman.co/mcp/account/multi-drive, where its access can be taken back.

## Skills

Claude Code, Cursor, Gemini CLI and Antigravity load two skills with the connector, and pick one by themselves when a request matches it. In Claude Code each is also a command, such as `/multi-drive:find`.

- `find` - a file found across every drive by its name, the words inside or when it changed, then read and answered from, with every drive it could not search named. Changes nothing.
- `tidy` - files moved, renamed and sorted into new folders, shown to you as a plan first and done only after you say yes to it. Nothing is deleted.

Examples:

- "Find the signed Northwind contract and tell me when it renews."
- "Which files changed in my OneDrive and Dropbox this week?"
- "Make a folder called Invoices December in my Dropbox and move this month's invoices into it."

## Tools

| Tool | Name |
|---|---|
| `drives_list` | List drives |
| `files_search` | Search files |
| `files_read` | Read a file |
| `files_move` | Move a file |
| `files_rename` | Rename a file |
| `folders_create` | Make a folder |
| `docs_edit` | Edit a Google Doc |

## Where your files go

Every client sends its calls to https://drive.lumman.co/mcp, run by Lumman. Signing in runs through the authorisation server that address names.

Lumman keeps no copy of your files: they are read from Google, Microsoft or Dropbox each time a client asks, and passed on only to the client you approved. The words of every file are screened for prompt attacks before they reach your AI client, and the words of everything a client writes before they reach your drive.

What the connector passes on, and to whom - the screening service among them - is in the privacy policy: https://lumman.co/privacy.

The tidy skill asks the client to show its plan and wait for your yes. What the connector itself enforces is each drive's Change files checkbox, set at https://lumman.co/mcp/account/multi-drive: while it is off, that drive takes no change, whatever a client asks. No tool deletes a file.

## Limits

- `docs_edit` works only on a Google Doc.
- Dropbox may match words in a file's name alone.
- Actions are limited per day and per month; past the limit, a call is refused with the time of the next one.
- A file whose words screen as a prompt attack is held back, and a call whose screening cannot finish is refused.

## Security

Report a vulnerability privately through GitHub, as [SECURITY.md](SECURITY.md) describes.

## Support

Write to the address under Contact Us in Lumman's privacy policy: https://lumman.co/privacy.

## Licence

The files in this repository are under the MIT licence in [LICENSE](LICENSE). The Multi Drive service they connect to is provided under Lumman's terms: https://lumman.co/terms.

Google Drive is a trademark of Google Inc. Use of this trademark is subject to Google Permissions. Google Docs is a trademark of Google LLC. OneDrive is a trademark of the Microsoft group of companies.
