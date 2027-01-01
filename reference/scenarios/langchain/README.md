# langchain

LangChain is an **orchestration framework**. It delegates the actual model call
to the underlying LLM client (e.g. `openai`), so it does **not** own inference —
that belongs to the LLM library and is captured as a child span. LangChain owns
the framework operations it performs directly: retrieval, planning, and tool
execution.

| Operation | Should be instrumented here | Status |
| --- | --- | --- |
| inference (`chat`) | No — delegates to the LLM client (`openai`) | ✅ Correctly not emitted |
| invoke_workflow | Yes — chain/graph execution | ✅ Implemented |
| invoke_agent (internal) | Yes — `create_agent` agent run | ✅ Implemented |
| retrieval | Yes — retriever runs the retrieval | ✅ Implemented with a [duration histogram](../../../docs/gen-ai/registry/metrics/gen_ai.retrieval.duration.md) |
| plan | Yes — Plan-and-Execute planning phase | ✅ Implemented |
| execute_tool | Yes — `BaseTool.invoke()` runs the tool | ✅ Implemented with a [duration histogram](../../../docs/gen-ai/registry/metrics/gen_ai.execute_tool.duration.md) |
| execute_tool (command) | Yes — `ShellToolMiddleware`'s `shell` tool runs a general command | ✅ Implemented with the same duration histogram |
| authorization decision | Yes — `AutoModeMiddleware` gates a configured tool | ✅ Implemented for approvals across automatic retries |

The `invoke_agent` example assumes content capture is enabled.

`gen_ai.retrieval.top_k` is read from `VectorStoreRetriever.search_kwargs["k"]`.
Other retrievers have no common limit setting, and LangChain tracing metadata
doesn't include it, so callback-based instrumentation can't capture it.

Each tool call records `gen_ai.execute_tool.duration` in seconds using the
same elapsed time as its span. The shell tool also records the agent name
from LangChain's `lc_agent_name` metadata.

The scenario runs `get_forecast` twice. With `handle_tool_error=True`,
LangChain returns a `ToolMessage` with `status="error"` and no error code,
so the span and metric use `error.type="_OTHER"`. With error handling
disabled, both use the fully qualified `ToolException` type. Only the
raised exception produces a correlated `gen_ai.execute_tool.exception` WARN log.

The internal agent invocation error handler records a correlated
`gen_ai.invoke_agent.exception` WARN log. This scenario does not exercise that path.

In `authorized_retries`, a mock classifier returns a low risk score. LangChain's
`AutoModeMiddleware` decides whether to call its handler for the guarded tool.
The handler records the system approval with a fresh local ID. The tool times
out twice before succeeding. Both middleware orders produce one tool span.

- Gate outside `ToolRetryMiddleware` — one approval covers all three attempts.
  The span carries the decision event's ID.
- Gate inside — three approvals produce three events. The span omits the ID.

The checks compare tool entries with exported events and spans. The tool
counter never determines the span attribute. The original unguarded calls
also omit the ID, so absence alone cannot distinguish these cases.
