---
title: Let an agent edit a Word contract, with every change tracked
summary: Connect an agent to the Docxodus MCP server, change one clause, and check that the edit arrives as a tracked change with a comment.
date: 2026-12-25
author: Open Source Legal
---
[Comparing two files](/articles/give-an-agent-word-tracked-changes) gives you a redline after the edits are done. Often you want the agent to make the edit itself, in your document, as a tracked change you can reject. The Docxodus MCP server does that. This walkthrough changes one clause of a short agreement and checks the result.

## What you need

Install the [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0). It includes `dnx`, which downloads the server and runs it on your machine. You also need an MCP client, such as Claude Desktop, Cursor or VS Code.

## Make a practice agreement

Create a folder for drafts. In it, save a Word document called `supply-agreement.docx` with these four paragraphs:

1. Supply Agreement
2. Delivery. The supplier must deliver within thirty days of each order.
3. Liability. The supplier is liable for all losses arising from late delivery.
4. Governing law. This agreement is governed by the laws of Texas.

## Connect the server

Add this entry to your client's MCP configuration, with the full path of your drafts folder. The server can open files inside that folder and nowhere else.

```json
{
  "mcpServers": {
    "docxodus": {
      "command": "dnx",
      "args": ["Docxodus.McpServer", "--yes"],
      "env": { "DOCXODUS_STORAGE_ROOT": "/absolute/path/to/drafts" }
    }
  }
}
```

Restart the client. The first start downloads the package, so give it a minute.

## Ask for one change

> Open supply-agreement.docx with changes tracked under the author name “Contract agent”. In the liability clause, replace “all losses arising from late delivery” with “direct losses arising from late delivery, up to the fees paid in the prior twelve months”. Add a comment saying why, and save the result as supply-agreement-redline.docx.

The agent opens the file, searches for the clause, replaces those words, adds the comment and saves a copy. Your original stays as it was.

## Check the result

Open `supply-agreement-redline.docx` in Word and choose **All Markup** on the **Review** tab. You should see one deletion and one insertion by “Contract agent”, and one comment. The other three paragraphs should show no change. Reject the deletion and the insertion in a disposable copy, and the clause should read as it did before.

To check without Word, read the document XML. This prints one `w:del` and one `w:ins`.

```bash
python -c "import zipfile,re; x=zipfile.ZipFile('supply-agreement-redline.docx').read('word/document.xml').decode(); print(*re.findall(r'<w:(?:ins|del) .*?</w:(?:ins|del)>', x), sep='\n')"
```

If the text changed but nothing is marked, the agent opened the file without tracking. Ask again and say that changes must be tracked.

## Add your own precedents

The new wording above came from you. An agent can also look it up. [OpenContracts](https://github.com/Open-Source-Legal/OpenContracts) stores a collection of agreements and has its own MCP server with tools to search them and read the passages it finds. Run a deployment, load your signed agreements, and add a second entry inside `mcpServers`:

```json
"opencontracts": {
  "command": "npx",
  "args": ["mcp-remote", "https://your-opencontracts-host/mcp/"]
}
```

Then ask the agent to find how your signed agreements limit liability, use that language in the draft, and name the source agreement in the comment. Open the source and compare the words before you rely on them. The [OpenContracts MCP guide](https://github.com/Open-Source-Legal/OpenContracts/blob/main/docs/mcp/README.md) covers sign-in for private collections.

The [Docxodus server guide](https://github.com/JSv4/Docxodus/tree/main/tools/mcp-server) lists every tool, including tables, footnotes, content controls and comparison.
