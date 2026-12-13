# Library Scout

Library Scout is a read-only open-source library reviewer for the CTO of Pita Labs. The notebook uses an explicit LangGraph tool loop, the hosted DeepWiki and Tavily MCP servers, and GPT-6 Luna. Review policy and assignment decisions are in [prompt.md](prompt.md).

[Open the executed Library Scout notebook in Google Colab](https://colab.research.google.com/drive/1Xs6K-bDgXfeGaryulTm56uhn9ky1-ZdJ?usp=sharing)

## Run in Google Colab

1. Open Google Colab and select **File → Upload notebook**, then upload `library_scout.ipynb`. A CPU runtime is sufficient.
2. In the **Secrets** sidebar, enable notebook access for the existing `OPENAI_API_KEY`, `TAVILY_API_KEY`, and `LANGSMITH_API_KEY` entries.
3. Run the dependency installation cell. If Colab requests a restart, restart and resume at the secret-loading cell. The notebook pins `langchain[mcp]==1.6.0`, `langgraph==1.3.3`, `langchain-openai==1.8.9`, and `langsmith==0.16.12`.
4. Run the remaining preflight cells. Check both MCP inventories, selected tools, smoke-test results, model access, and trace confirmation.
5. Run the system message, graph and diagram, and traced-turn cells. The graph must report all four selected tools.
6. Run test conversations A–E in order. Test A deliberately reuses its thread for the CrewAI follow-up. Each other conversation creates a new thread.
7. Run the final flush and shutdown cell. In LangSmith, open project `library-scout` and locate the `library-scout-turn` runs by their printed run IDs. Use their `thread_id` metadata to associate related turns. Record real findings in [traces.md](traces.md).

To ask your own questions before shutdown, call `await review_turn("Review owner/name", my_thread_id)`. Create a new thread ID with `str(uuid4())` for a new conversation and reuse it for follow-ups. After shutdown, rerun graph setup to start a fresh graph and checkpointer. The diagram uses the external Mermaid renderer from `draw_mermaid_png()`.

## Validation

The executed notebook includes both MCP inventories and selections, passing MCP smoke tests, the rendered graph, responses for A–E including the CrewAI follow-up, and the unsuccessful post-improvement retest. [traces.md](traces.md) distinguishes the saved LangGraph and CrewAI test outputs from the earlier public baseline runs. The retest reached the tool-loop limit before issuing a verdict, and further optimization is closed for this homework.

## Submission files

- [library_scout.ipynb](library_scout.ipynb) contains the runnable Colab notebook, preflight, graph, and test cells.
- [prompt.md](prompt.md) records the specification, design decisions, and improvement attempt.
- [traces.md](traces.md) records the A–D trace analysis, the E result, and the retest outcome.
- [README.md](README.md) provides the runtime and execution instructions.

Use the course submission instructions for packaging and delivery. The original handout and separate trace-question wording are unavailable in this workspace.
