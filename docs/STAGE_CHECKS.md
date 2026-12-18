# Stage-by-stage smoke checks

While building the assistant I verified each stage of the graph on its own before wiring the next one in. These one-liners can be run from the repo root after `pip install -r requirements.txt` and creating `.env` from `.env.example`.

| Stage | What it checks |
|---|---|
| 1 | LLM client is configured |
| 2 | Product-catalog RAG tool returns results |
| 3 | Product sub-agent answers a catalog question |
| 4 | Support sub-agent looks up an order |
| 5 | Structured-output classifier splits a mixed request into tasks |
| 6 | Full graph routes, runs sub-agents and synthesizes one answer |
| 7 | Human-in-the-loop interrupt asks for a missing order ID, then resumes |
| 8–9 | Text REPL and voice mode |

```bash
# Stage 1 – LLM
python -c "from src.config import llm; print(llm.invoke('Say hello').content)"

# Stage 2 – catalog search tool
python -c "from src.tools import search_product_catalog; print(search_product_catalog.invoke({'query': 'wireless headphones'}))"

# Stage 3 – product sub-agent
python -c "
from langchain_core.messages import HumanMessage, SystemMessage
from src.nodes import product_subgraph, PRODUCT_PROMPT
r = product_subgraph.invoke({'messages': [SystemMessage(content=PRODUCT_PROMPT), HumanMessage(content='Show me headphones under 15000')]})
print(r['messages'][-1].content)"

# Stage 4 – support sub-agent
python -c "
from langchain_core.messages import HumanMessage, SystemMessage
from src.nodes import support_subgraph, SUPPORT_PROMPT
r = support_subgraph.invoke({'messages': [SystemMessage(content=SUPPORT_PROMPT), HumanMessage(content='Status of order ORD102?')]})
print(r['messages'][-1].content)"

# Stage 5 – intent classifier (structured output)
python -c "
from src.config import llm
from src.state import ClassificationResult
c = llm.with_structured_output(ClassificationResult)
r = c.invoke('Classify: My order ORD102 is late show me alternatives')
print('Mixed:', [t.agent for t in r.tasks], 'synthesis:', r.requires_synthesis)"

# Stage 6 – full graph
python -c "
from langchain_core.messages import HumanMessage
from src.graph import axiomcart_graph
r = axiomcart_graph.invoke({'messages': [HumanMessage(content='ORD102 is late, show me headphones')], 'user_query': 'ORD102 is late, show me headphones'}, {'configurable': {'thread_id': 'test-006'}})
print(r['final_answer'])"

# Stage 7 – human-in-the-loop interrupt / resume
python -c "
from langchain_core.messages import HumanMessage
from langgraph.types import Command
from src.graph import axiomcart_graph
cfg = {'configurable': {'thread_id': 'test-hitl'}}
r = axiomcart_graph.invoke({'messages': [HumanMessage(content='Where is my order?')], 'user_query': 'Where is my order?'}, cfg)
if r.get('__interrupt__'):
    print('Agent asks:', r['__interrupt__'][0].value)
    r = axiomcart_graph.invoke(Command(resume='ORD102'), cfg)
print(r['final_answer'])"

# Stages 8 & 9 – interactive
python -m src.main          # text REPL
python -m src.main --voice  # voice mode
```
