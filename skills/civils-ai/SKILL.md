---
name: civils-ai
description: Search and cite engineering documents through the Civils.ai MCP server, covering codes of practice, standards, regulations, guidelines and circulars (including Singapore SCDF, BCA, URA, LTA, PUB, NEA, SS standards, CORENET X, Green Mark) and the user's own project documents. Use for any building compliance or code question, to find or quote a clause or requirement, or to link to the source PDF page.
---

# Civils.ai MCP

The Civils.ai MCP server lets you search engineering documents and cite them. It searches two kinds of source:

- **Libraries**: codes of practice, standards, regulations, guidelines and circulars. Public libraries are open to every account. Private libraries belong to the user's organization.
- **Projects**: the user's own uploaded documents, such as drawings, specifications, reports and borehole logs. Each project has a numeric project ID.

**For any question about a code of practice, regulation or building compliance (for example Singapore fire safety, accessibility, planning or structural requirements), search Civils.ai before answering. Never answer from memory.**

## Connecting

- **Endpoint:** `https://mcp.civils.ai/mcp` (Streamable HTTP)
- **Authentication:** either of these:
  - **OAuth (recommended):** add the server as a remote MCP connector. The client opens a Civils.ai sign-in and consent page. Users can revoke access later under connected apps in their Civils.ai settings.
  - **API key:** send a Civils.ai API key as a bearer token: `Authorization: Bearer <API_KEY>`. Keep the key in the client's secret settings or an environment variable, never in chat or a repository.

Example client config:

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

Leave out `headers` to use OAuth.

If the Civils.ai tools aren't available in this session, tell the user to connect the server at `https://mcp.civils.ai/mcp` and sign in, rather than answering from general knowledge.

## Tools

| Tool | Use it to | Required arguments |
|---|---|---|
| `retrieve_library_contexts` | Answer a question in natural language from libraries | `query` |
| `search_library_keyword` | Find exact words, clause numbers or defined terms | `query` |
| `search_library_file_names` | Find a document by title or code, such as "BS 8004" or "Fire Code" | `query` |
| `list_libraries` | Find library IDs and category IDs | none |
| `list_library_documents` | Page through the documents in one library | `library_id` |
| `read_library_page` | Read the full text of one library page | `record_id`, `page` |
| `retrieve_contexts` | Answer a question from one project's documents | `query`, `project_id` |
| `get_document_url` | Get a link to the PDF for the user to open, at a given page | `record_id` |

## Choosing a tool

1. **Question about a code, standard or regulation, in natural language** → `retrieve_library_contexts`.
2. **Exact wording, a clause number such as "6.3.3", or a defined term** → `search_library_keyword`.
3. **The user names a document but you don't have its record ID** → `search_library_file_names` with part of the title or code.
4. **To narrow a library search** → call `list_libraries` first. Then filter with `library_ids`, `category_ids`, `scope` (`"public"` or `"private"`), `document_types` (`"regulation"`, `"guideline"` or `"circular"`) or `effective_start_date` (`YYYY-MM-DD`).
5. **When a result is cut off, or a clause runs onto the next page** → `read_library_page` with the result's `record_id` and `page`. Read `page - 1` or `page + 1` to follow the text.
6. **Question about the user's project** → `retrieve_contexts`.
   - `project_id` is required, and no tool lists projects. If the user hasn't given an ID, ask for it. Don't guess one.
   - To search only some documents, pass their record IDs in `document_ids`.
7. **Every answer that cites a page** → `get_document_url` for each page used (see References).

A question can need both kinds of source. For example, "Does our pile design meet the minimum cover in the code?" needs `retrieve_contexts` for the project and `retrieve_library_contexts` for the standard.

## Editions and effective dates

- **Default to the latest edition in force.** When several editions of a document come back, answer from the most recent one.
- **Older projects:** if the user mentions an older project, a submission or approval date, or a specific earlier edition (e.g. "Fire Code 2018"), answer from the edition that applied then. Use `effective_start_date`, `search_library_file_names` and document dates to find it.
- **Say which edition you used** in every answer, for example: "Based on the latest edition: SCDF Fire Code 2023. Let me know if you need an earlier edition for an older project."
- **Conflicts:** if documents disagree (for example an older agency design spec against the current code), say so and state which one governs.

## Writing good queries

- For `retrieve_contexts` and `retrieve_library_contexts`, write the query as a full question or topic: "manual fire alarm call point mounting height above floor level", not "call point".
- For `search_library_keyword`, use the exact words you expect to find on the page.
- For `search_library_file_names`, use 1 to 10 words from the title or document code.
- `top_k` can be from 1 to 50 (default 20). Results can be fewer than `top_k`, because passages of low relevance are removed.
- If the first search finds nothing useful, rephrase the query, use different terms or synonyms, or remove filters before you tell the user that nothing was found.

## Reading results

- Each passage has `text`, `record_id`, `file_name`, `page`, `score` and `bbox`. Library results also have `library_id` and `library_name`.
- There is at most one passage per page, and the best passage comes first.
- `bbox` marks where the matched text sits on the page. Each box has `page` (starting at 1) and `left`, `top`, `width` and `height` as percentages of the page (0 to 100). For a drawing, `bbox` is empty.
- If the server finds nothing, it returns the text `No relevant context found.` or an empty list.

## Answering and citing

- Base answers only on the passages that the tools return. If the passages don't answer the question, say so. Don't fill the gap from general knowledge.
- Cite every claim with its document, clause and page, for example *(SCDF Fire Code 2023, Cl. 6.3.3(c), p. 136)*.
- When the exact wording matters, such as a requirement, a limit or a "shall" clause, quote the text word for word.
- For project passages, if your instructions ask for `[SOURCE: id]` citations, put only the `source` value of the passage in them.

Answer format:

1. **The direct answer first**: the figure or requirement.
2. **Conditions and exemptions**, briefly.
3. **Edition line**: which edition was used, and an offer to check an earlier one.
4. **References**: one clickable link per page used.

## References (document links)

- For every page you cite, call `get_document_url` with the passage's `record_id` and `page`. It doesn't count toward the daily usage limit.
- Give the link as markdown, with the `url` exactly as the tool returns it: `[SCDF Fire Code 2023 – Cl. 6.3.3(c), p. 136](<url>)`. Don't shorten, change or rebuild it, and don't build PDF links yourself.
- If `get_document_url` accepts a `bbox` or highlight argument, pass the passage's `bbox` so the preview highlights the section you used. Otherwise put the quoted clause under the link so the user can find it on the page.
- A link stops working at `expires_at`. If the user says a link doesn't open, call `get_document_url` again for a new one.

## Errors

The tools return errors as text. Read the text and act on it:

| Error starts with | What to do |
|---|---|
| `Authentication failed` | Ask the user to reconnect the server or check their API key. |
| `Access denied` | The user can't access that project, library or document. Tell them, and don't retry. |
| `Not found` | Check the ID. Get IDs again from `list_libraries` or from a search result. |
| `Invalid request` | Fix the arguments as the error text says, then try again. |
| `Not enough credit` | Tell the user that their Civils.ai account is out of credit. |
| `Too many requests` | The user has reached a rate or daily limit. Tell them, and don't retry many times in a row. |
| `Timed out` / `The Civils.ai service is not available` | Try once more. If it fails again, tell the user. |

## Example workflows

**Singapore code question**
> "What height should a manual fire alarm call point be in Singapore?"

1. `retrieve_library_contexts` with `{"query": "manual fire alarm call point mounting height above finished floor level"}`
2. Answer from the latest SCDF Fire Code passage, quoting the "shall" clause.
3. `get_document_url` with the passage's `record_id` and `page`, and give the clickable link.
4. End with the edition line.

**Older project**
> "What was the call point height under the 2013 Fire Code? This is for a building approved in 2016."

1. `search_library_file_names` with `{"query": "Fire Code 2013"}` to find the edition.
2. `retrieve_library_contexts` or `search_library_keyword`, filtered to that document's library, or with `effective_start_date`.
3. Answer from that edition, note that the requirement has since changed if the newer edition differs, and link both pages.

**Clause from a standard**
> "What does BS 8004 say about pile spacing?"

1. `search_library_file_names` with `{"query": "BS 8004"}` to confirm that the document is in a library.
2. `retrieve_library_contexts` with `{"query": "minimum pile spacing", "library_ids": [<id>]}`
3. `read_library_page` on the best result for the full clause, and read the next page if the clause continues.
4. Quote the clause, cite the page, and link it with `get_document_url`.

**Project question**
> "What sump pump is specified for project 30?"

1. `retrieve_contexts` with `{"query": "sump pump specification", "project_id": 30}`
2. Answer from the passages, citing each `file_name` and `page`, with `get_document_url` links.

**Exact term**
> "Find every mention of 'design working life' in our private regulations."

1. `search_library_keyword` with `{"query": "design working life", "scope": "private", "document_types": ["regulation"]}`
2. List the matches by document and page.
