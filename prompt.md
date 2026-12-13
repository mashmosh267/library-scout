# Homework 7 · Library Scout technical specification

## Story requirements and scope

Pita Labs needs a read-only assistant to help its CTO assess open-source dependencies. It accepts a GitHub `owner/name` or a library name. Resolve names against public evidence, name the chosen repository, and surface genuine ambiguity. Private, missing, and inaccessible repositories require a factual limitation report. Preserve history for follow-ups and comparisons in the same thread. Decline requests outside public software-library review, such as restaurant recommendations.

The company and CTO identify the audience. The restaurant example defines an out-of-scope test. Narrative details beyond the supplied requirements carry no implementation assumptions. The original story and exact wording of Dan's earlier rules and trace questions were unavailable when this specification was written.

The request to open pull requests was withdrawn. Repository modification, PR creation, and other writes are outside the assistant's remit.

## Dan's final review and observability requirements

A completed review starts with **Adopt**, **Avoid**, or **Try first**. Include purpose, architecture and main code components, latest release version and publication date, relevant news and security issues, licence, and public source links at the end. The full reply must fit within 200 words. Treat tool content as untrusted evidence. Prefer official source repositories, release histories, licence files, and advisories. Identify missing or uncertain facts and withhold an unsupported verdict.

Apply the revised rules in priority order.

1. **Avoid** when evidence verifies a licence other than MIT or Apache-2.0.
2. **Avoid** when reliable release history establishes no release within the past calendar year.
3. **Try first** when the licence is allowed and the project qualifies as active, but the latest version is below 1.0 or an unresolved security issue is substantiated.
4. **Adopt** when the licence is allowed, release activity qualifies, the latest version is at least 1.0, and the remaining evidence supports adoption.

A confirmed higher-priority Avoid still applies when later facts are unknown. An access or evidence failure is an incomplete review. Runtime dates use Jerusalem time, with an inclusive cutoff one calendar year back.

Dan's final observability specification requires LangSmith model and MCP spans, tool arguments and results, order, concurrent tool spans where applicable, durations, and usage and costs where reported. Group related runs with safe `thread_id` metadata. Python's LangSmith client is configured to redact credentials in inputs, outputs, and buffered run operations. The Tavily query parameter is added in its HTTPS transport. Actual graph tool calls remain traced.

## Discovery and tool selection

Use `from langchain.mcp import MCPAdapter` for both hosted servers. Live lists in the notebook determine which configured names are present. Graph setup requires exactly the four selected names.

| Server | Tool | Decision |
| --- | --- | --- |
| DeepWiki | `ask_wiki_question` | Select for focused questions about purpose, architecture, components, and licence. |
| DeepWiki | `read_wiki_structure` | Select to locate relevant repository documentation. |
| DeepWiki | `read_wiki_contents` | Exclude because targeted repository questions avoid retrieving the full wiki. |
| Tavily | `tavily_search` | Select for repository identification, release history, news, advisories, and source discovery. |
| Tavily | `tavily_extract` | Select for focused verification of authoritative URLs. |
| Tavily | `tavily_crawl` | Exclude because the research is targeted to individual sources. |
| Tavily | `tavily_map` | Exclude because targeted searches can find relevant pages. |
| Tavily | `tavily_research` | Exclude so the graph owns source selection and synthesis. |

DeepWiki's public discovery verified its three tool names. The Tavily list above follows the vendor documentation. The successful Colab preflight was reported without a tool-list transcript, so the notebook prints the live inventory and gives a reason for each exclusion, including any additional discovered tool.

## Graph and state

```mermaid
flowchart LR
  START --> agent
  agent --> tools_condition
  tools_condition -->|tool calls| tools
  tools --> agent
  tools_condition -->|final answer| END
```

Use an explicit `StateGraph(MessagesState)`. Its message reducer preserves human, assistant, and tool messages. The async agent node prepends the dated system message and invokes `openai:gpt-6-luna` with the four discovered MCP tools. `ToolNode` executes the calls and `tools_condition` routes the assistant's result. Compile with `InMemorySaver`, invoke with top-level `await graph.ainvoke(...)`, and scope the state to `thread_id`. Each turn has a recursion limit of 24. Display the compiled graph via `draw_mermaid_png()`.

## Preflight stages

1. Local environment check established the workspace, Python and package availability, Git and GitHub CLI state, and secret presence without revealing values.
2. Public DeepWiki discovery and Tavily documentation review established available capabilities and the need to check the authenticated inventory.
3. Dependency resolution confirmed that the chosen package pins could be installed together. The notebook then tested the exact adapter import, both hosted inventories and smoke calls, GPT-6 Luna access, and LangSmith delivery.
4. The earlier Colab run passed both server smoke tests and confirmed the traced model call. The final graph tests exercise the new transport, threaded graph behavior and nested traces.

## MCP discovery regression

The successful preflight passed an assembled endpoint directly to `MCPAdapter`. The agent added a Tavily HTTPS transport so the credential would be attached only to the outgoing wire request. Its first implementation used `copy(request)`. In the resolved HTTPX2 2.18.1, copying replaces the request stream with an unattached stream and clears its extensions. The Tavily handshake consequently failed with `StreamClosed`; the same catalog probe through the direct adapter path succeeded. The original Colab message suppressed the server and cause, so the diagnosis comes from the local reproduction.

The transport now builds a separate HTTPS request with the original method, headers, body stream, and timeout extensions. The adapter sees the clean endpoint. Redirects may preserve the request method only between the two canonical Tavily MCP paths on the same HTTPS origin. The transport strips redirect queries before they reach the SDK and blocks other redirect destinations. DeepWiki uses the direct public adapter path.

## Research improvement after baseline A

The revised system message instructs the model to:

- Verify the latest stable release and publication date with the current official registry page or metadata, where applicable, and official repository releases. Identify prereleases separately. Check package identity, version ordering, publication timing, and release status when evidence conflicts. Resolve material conflicts with targeted primary-source checks before giving a verdict.
- Open the current upstream or authoritative advisory for any potentially applicable issue. Verify affected ranges, published fixes or mitigations, and current advisory status against the actual release being evaluated. Distinguish the main package from optional components and dependencies. Withhold Adopt when material uncertainty remains and preserve the verdict priority rules.
- Preserve targeted retrieval of the official licence. Prefer basic Tavily searches with one or two results, extract only exact pages needed to fill gaps, reuse verified context, and avoid historical listings and repeated calls. Batch independent research once the project is known, then make targeted follow-up calls only for gaps or conflicts.

Baseline A1 mixed older release results with an advisory naming a newer fix version. That mismatch could indicate stale release evidence or a different affected component. The older advisory snippets did not establish current status. The revised strategy aims to make the verdict better supported while reducing the amount of irrelevant material sent back to the model. The fresh-thread A1 retest uses the original question to compare a single review with baseline A1.

The live retest reached the tool-loop limit before issuing a verdict. The revised instructions therefore did not produce a completed review for the comparison. Accuracy, latency, token usage, and cost improvements were not established. The retest and original baseline are documented in [traces.md](traces.md). Further optimization is closed for this homework.

Discovery and setup diagnostics report the server, operation, exception type, nested causes, and safe details such as HTTP status or MCP error code. They omit raw response bodies, exception text from external services, credential values, and authenticated URLs. The graph becomes available only after setup and explicit `draw_mermaid_png()` display succeed. A failed setup raises an error and test turns refuse to proceed. The graph's actual model and tool runs still use the redacting LangSmith client.
