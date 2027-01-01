# Authorization Decision Event

> **[Semantic Convention](../../docs/gen-ai/registry/events/gen_ai.authorization.decision.md)**

## Required

| Attribute | Supporting Libraries |
| --- | --- |
| gen_ai.authorization.decider.type | [langchain], [pydantic-ai] |
| gen_ai.authorization.decision.id | [langchain], [pydantic-ai] |
| gen_ai.authorization.decision.outcome | [langchain], [pydantic-ai] |
| gen_ai.tool.name | [langchain], [pydantic-ai] |

## Conditionally Required

| Attribute | Supporting Libraries |
| --- | --- |
| gen_ai.authorization.policy.id | (none) |
| gen_ai.authorization.policy.version | (none) |
| gen_ai.tool.call.id | [langchain], [pydantic-ai] |

## Recommended

| Attribute | Supporting Libraries |
| --- | --- |
| gen_ai.authorization.decision.reason | (none) |

## Opt-In

| Attribute | Supporting Libraries |
| --- | --- |
| gen_ai.authorization.decider.reference | (none) |
| gen_ai.authorization.request.version | (none) |

[langchain]: ../scenarios/langchain/scenario.py
[pydantic-ai]: ../scenarios/pydantic-ai/scenario.py
