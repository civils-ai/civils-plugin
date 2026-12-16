# Civils.ai Plugin

Search and cite codes of practice, standards, regulations and your own project documents from inside your AI agent, using the [Civils.ai](https://civils.ai) MCP server.

This plugin bundles two things:

- **The Civils.ai MCP server** (`https://mcp.civils.ai/mcp`), which gives the agent tools to search engineering libraries and project documents and to link to source PDF pages.
- **The `civils-ai` skill**, which tells the agent when and how to use those tools: which tool to pick, how to handle document editions, and how to cite every answer with a clause, page and clickable link.

With it, an agent answers building-compliance and code questions from the actual documents instead of from memory. Coverage includes Singapore SCDF, BCA, URA, LTA, PUB, NEA, SS standards, CORENET X and Green Mark, international standards such as BS codes, your organization's private libraries, and documents uploaded to your Civils.ai projects.

## Example questions

- "What height should a manual fire alarm call point be in Singapore?"
- "What was the call point height under the 2013 Fire Code? This building was approved in 2016."
- "What does BS 8004 say about pile spacing?"
- "What sump pump is specified for project 30?"
- "Find every mention of 'design working life' in our private regulations."

A typical answer gives the requirement first, then any conditions or exemptions, states which edition of the document was used, and ends with links that open the source PDF at the cited page, for example:

> *(SCDF Fire Code 2023, Cl. 6.3.3(c), p. 136)*

## Installation

### Claude Code

Add this repository as a plugin marketplace, then install the plugin:

```
/plugin marketplace add civils-ai/civils-plugin
/plugin install civils-ai@civils-ai
```

On first use, Claude Code opens a Civils.ai sign-in page to authorize the connection (OAuth).

### Other MCP clients

Add the server to your client's MCP configuration:

```json
{
  "mcpServers": {
    "civils-ai": {
      "type": "http",
      "url": "https://mcp.civils.ai/mcp"
    }
  }
}
```

Then load the skill instructions into your agent. Use [`skills/civils-ai/SKILL.md`](skills/civils-ai/SKILL.md) if your client supports skills, or paste [`mcp_skills.md`](mcp_skills.md) into its system prompt or custom instructions.

## Authentication

The server accepts either method:

| Method | How |
|---|---|
| **OAuth** (recommended) | Leave out any `headers`. Your client opens a Civils.ai sign-in and consent page. You can revoke access later under connected apps in your Civils.ai settings. |
| **API key** | Send your key as a bearer token, as shown below. |

```json
{
  "mcpServers": {
    "civils-ai": {
      "type": "http",
      "url": "https://mcp.civils.ai/mcp",
      "headers": { "Authorization": "Bearer ${CIVILS_API_KEY}" }
    }
  }
}
```

Keep the API key in an environment variable or your client's secret settings. Never commit it to a repository or paste it into chat.

## Tools

| Tool | Purpose | Required arguments |
|---|---|---|
| `retrieve_library_contexts` | Answer a natural-language question from code and standard libraries | `query` |
| `search_library_keyword` | Find exact words, clause numbers or defined terms | `query` |
| `search_library_file_names` | Find a document by title or code, such as "BS 8004" | `query` |
| `list_libraries` | List library IDs and category IDs for filtering | none |
| `list_library_documents` | Page through the documents in one library | `library_id` |
| `read_library_page` | Read the full text of one library page | `record_id`, `page` |
| `retrieve_contexts` | Answer a question from one project's documents | `query`, `project_id` |
| `get_document_url` | Get a link that opens the PDF at a given page | `record_id` |

Library searches can be filtered by `library_ids`, `category_ids`, `scope` (`public` or `private`), `document_types` (`regulation`, `guideline` or `circular`) and `effective_start_date`. See the skill file for full guidance on choosing tools, writing queries and reading results.

## Sources searched

- **Libraries**: codes of practice, standards, regulations, guidelines and circulars. Public libraries are open to every account; private libraries belong to your organization.
- **Projects**: your own uploaded drawings, specifications, reports and borehole logs. Each project has a numeric ID, which you give the agent when you ask about it (there is no tool that lists projects).

## Repository layout

```
.
├── .claude-plugin/
│   ├── marketplace.json   # Marketplace listing for Claude Code
│   └── plugin.json        # Plugin manifest (name, version, homepage)
├── .mcp.json              # MCP server configuration
├── skills/
│   └── civils-ai/
│       └── SKILL.md       # Skill instructions loaded by the agent
├── mcp_skills.md          # Standalone copy of the skill for other clients
└── README.md
```

`mcp_skills.md` has the same content as `skills/civils-ai/SKILL.md`. If you edit one, update the other to match.

## Troubleshooting

| Message | What it means |
|---|---|
| `Authentication failed` | Reconnect the server, or check your API key. |
| `Access denied` | Your account can't access that project, library or document. |
| `Not enough credit` | Your Civils.ai account is out of credit. |
| `Too many requests` | You've reached a rate or daily limit. Try again later. |
| `The Civils.ai service is not available` | Temporary outage. Try again shortly. |
| A document link no longer opens | Links expire. Ask the agent for the reference again to get a fresh link. |

## Links

- Documentation: [civils.ai/docs/mcp](https://civils.ai/docs/mcp)
- Website: [civils.ai](https://civils.ai)
