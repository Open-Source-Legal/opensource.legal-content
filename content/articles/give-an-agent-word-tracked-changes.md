---
title: Give an AI agent Word tracked changes
summary: Wrap an open-source redline engine in a small MCP server, then check its output against a change you already know.
date: 2026-12-20
author: Open Source Legal
---
A model can rewrite a clause. A lawyer then wants the result as a Word file with tracked changes, and those are a specific XML structure inside the file. Give the agent a tool that computes them. This walkthrough builds one in about twenty lines and tests it on a one-sentence agreement.

## What you need

Python 3.11 or later and two packages. The redline engine is a prebuilt binary inside the wheel, so there is no Microsoft Word, LibreOffice or .NET to install.

```sh
pip install "python-redlines[docxodus]" "mcp>=2"
```

## Write the tool

Save this as `redline_server.py`. It exposes one tool, `redline`, over the Model Context Protocol. Any MCP client can call it.

```python
from pathlib import Path

from mcp.server.mcpserver import MCPServer
from python_redlines import DocxodusEngine

mcp = MCPServer("redline")
engine = DocxodusEngine()


@mcp.tool()
def redline(original: str, modified: str, output: str, author: str = "Agent") -> str:
    """Compare two .docx files and write a third whose differences are native
    Word tracked changes. Arguments are file paths."""
    data, _, _ = engine.run_redline(author, Path(original), Path(modified))
    Path(output).write_bytes(data)
    return f"Wrote {output} ({len(data)} bytes)"


if __name__ == "__main__":
    mcp.run()
```

On version 1 of the `mcp` package the class is `FastMCP`, imported from `mcp.server.fastmcp`. The rest is the same.

## Connect an agent

Register the server with your MCP client. Most clients read a JSON entry like this one. Use absolute paths.

```json
{
  "mcpServers": {
    "redline": {
      "command": "python",
      "args": ["/absolute/path/to/redline_server.py"]
    }
  }
}
```

The server runs on your machine and the documents stay there. The agent sends file paths and gets a file path back.

## Check it against a known change

Make the practice pair from [Compare two Word contracts with tracked changes](/articles/compare-word-contracts). `original.docx` says “The supplier must deliver within thirty days.” `revised.docx` says “fifteen”.

Ask the agent to redline the two files into `redline.docx`. Open the result in Word and choose **All Markup** on the **Review** tab. You should see “thirty” deleted and “fifteen” inserted, both attributed to “Agent”. If the change runs the other way, the agent passed the files in the wrong order.

To check without Word, read the document XML. A tracked insertion is a `w:ins` element and a deletion is a `w:del`. For the practice pair this prints one of each.

```sh
python -c "import zipfile,re; x=zipfile.ZipFile('redline.docx').read('word/document.xml').decode(); print(*re.findall(r'<w:(?:ins|del) .*?</w:(?:ins|del)>', x), sep='\n')"
```

## When the agent needs to edit, not just compare

The same engine ships its own MCP server with tools to open, search, edit, comment on and compare a document. It needs the .NET 10 SDK. [Let an agent edit a Word contract](/articles/edit-a-word-contract-with-an-agent) walks through one tracked edit.

To give the agent a whole document repository to search and cite, connect it to the MCP endpoint of an [OpenContracts](https://github.com/Open-Source-Legal/OpenContracts) deployment. Browse the [tool directory](/directory) for other redlining and document comparison projects.
