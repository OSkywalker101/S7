# Unit IV — LangChain (Exam Notes)

## Syllabus
Introduction to LangChain, Chat Models, Streaming Chat Models, Creating Multiple LLM Generations, LangChain Prompt Templates, LangChain Expression Language (LCEL), Using PromptTemplate with Chat Models, Output Parsers, LangChain Evals, OpenAI Function Calling, Parallel Function Calling, Function Calling in LangChain, Extracting Data with LangChain, Query Planning, Creating Few-Shot Prompt Templates, Limitations with Few-Shot Examples, Saving and Loading LLM Prompts, Prompt Chaining, Reasoning with language agents.

---

## 1. Introduction to LangChain
- **LangChain** is a framework for building applications powered by Large Language Models (LLMs).
- Moves from a single LLM question to a **complete, reusable application**.
- Helps format inputs, communicate with models, chain operations, retrieve relevant info, and produce structured outputs.
- Supports migration from one LLM to another with less code change (provider abstraction).

### Why LangChain
- **Enhance data awareness**: connect LLMs to external data sources (docs, DBs, APIs).
- **Enhance agency**: enable LLMs to use tools/actions (search, calculators, APIs) and make decisions in workflows.

### Core Modules (common)
1. **Model I/O**: prompts, model calls, output parsing.
2. **Retrieval**: load/split/embed/retrieve external data.
3. **Chains**: sequence multiple steps/components.
4. **Memory**: retain conversation/context (where used).
5. **Agents**: LLM decides actions/tools dynamically.
6. **Callbacks/Tracing/Evals**: observe, debug, evaluate.

---

## 2. Chat Models
- **Chat models** are LLMs designed for conversational message-based interaction (chatbots/assistants).
- Input/Output are messages with roles (not just one raw string).
- Common message roles:
  - SystemMessage: instructions/behavior/role.
  - HumanMessage: user input.
  - AIMessage: model response.

### Basic workflow
1. User input
2. Messages passed to chat model
3. Model generates AIMessage response

### Example (concept)
`python
from langchain_openai.chat_models import ChatOpenAI
from langchain.schema import SystemMessage, HumanMessage

chat = ChatOpenAI(temperature=0.5)
msgs = [SystemMessage(content="Translate English to French."),
        HumanMessage(content="I love programming.")]
resp = chat.invoke(msgs)
`

---

## 3. Streaming Chat Models
- **Streaming** returns output incrementally (token/chunk by token) instead of waiting for full response.
- Improves perceived latency and UX for long answers/chat UIs.

### Example (concept)
`python
for chunk in chat.stream(messages):
    print(chunk.content, end="", flush=True)
`

---

## 4. Creating Multiple LLM Generations
- Generate multiple responses for same/different prompts (creative variants, alternatives, batch tasks).
- Useful for: brainstorming, multiple candidate answers, bulk processing.

### Batch processing
- atch() sends multiple message sets and returns multiple responses in one operation.
- Can control concurrency with RunnableConfig(max_concurrency=...).

`python
from langchain_core.runnables import RunnableConfig
config = RunnableConfig(max_concurrency=5)
results = chat.batch([messages] * 10, config=config)
`

---

## 5. LangChain Prompt Templates
- **Prompt Template**: reusable structure that dynamically generates prompts by inserting values into placeholders.
- Benefits: reproducibility, consistency, easier maintenance, separation of prompt text and variables.

### PromptTemplate (text)
`python
from langchain_core.prompts import PromptTemplate
prompt = PromptTemplate.from_template("What is a good name for a company that makes {product}?")
print(prompt.format(product="colorful socks"))
`

### ChatPromptTemplate (chat)
- Better for chat apps; supports system/human/AI roles.
`python
from langchain_core.prompts import ChatPromptTemplate
chat_prompt = ChatPromptTemplate.from_messages([
    ("system", "You are a helpful assistant that translates {input_language} to {output_language}."),
    ("human", "{input}")
])
messages = chat_prompt.format_messages(input_language="English", output_language="French", input="I love programming.")
`

### PromptTemplate vs ChatPromptTemplate
| Feature | PromptTemplate | ChatPromptTemplate |
|---|---|---|
| Output | Single text prompt | Structured chat messages |
| Roles | No explicit roles | system/human/AI roles |
| Use | Simple text completion | Conversational apps |

---

## 6. LangChain Expression Language (LCEL)
- **LCEL** composes components/runnables into pipelines using the pipe operator |.
- Output of left component becomes input to right component.
- Makes chains readable and modular.

`python
chain = prompt | model | parser
response = chain.invoke({"topic": "AI"})
`
- prompt formats input -> model generates -> parser structures output.

---

## 7. Using PromptTemplate with Chat Models
- Combine PromptTemplate/message prompt templates with chat models for dynamic system/human messages.
- Example: dynamic translator system message ({input_language} -> {output_language}) + human message containing text.
- **System only**: gives instruction but no actual input text.
- **System + Human**: instruction + actual content to process (usual pattern).

---

## 8. Output Parsers
- Convert unstructured LLM text into structured formats (JSON, list, dict, Pydantic objects, etc.).
- Important for reliable downstream processing.

### Working
1. get_format_instructions() adds expected format to prompt
2. LLM generates text
3. Parser parses/validates into structured object

### Common parsers
- **StrOutputParser**: plain string.
- **CommaSeparatedListOutputParser / List parser**: list output.
- **JSON parser**: JSON output.
- **PydanticOutputParser**: validates against Pydantic schema.
- **Datetime parser**: datetime values.
- **Enum parser**: one of allowed values.
- **Auto-fixing parser**: asks LLM to fix malformed output.
- **Retry parser**: retries with error info when parsing fails.

### Pydantic parser example (concept)
`python
from pydantic import BaseModel, Field
from langchain_core.output_parsers import PydanticOutputParser

class BusinessName(BaseModel):
    name: str = Field(description="Name of the business")
    rating_score: float = Field(description="Rating score")

parser = PydanticOutputParser(pydantic_object=BusinessName)
chain = prompt | model | parser
`

---

## 9. LangChain Evals
- **Evaluation** measures quality/correctness of LLM app outputs.
- **LangSmith** helps trace, test, evaluate, monitor, and compare LLM apps (incl. LangChain apps).
- Most evals use test cases (input/output pairs with reference answers).
- Reference answers may be human-curated or generated.
- Useful for comparing prompt/model/chain changes and catching regressions.

---

## 10. OpenAI Function Calling / Function Calling in LangChain
- **Function calling** lets an LLM decide when an external function/tool is needed and generate structured arguments for it.
- LLM does not execute the function itself; your app executes it and can feed result back.

### Flow
1. User asks a question
2. LLM detects tool/function is needed
3. LLM outputs function name + arguments (structured)
4. Application executes function/tool
5. Result returned to LLM/user for final answer

### In LangChain
- Bind tools/functions to model; model returns tool calls.
- Used for calculators, search, DB lookup, APIs, extraction, etc.

---

## 11. Parallel Function Calling
- Model can request **multiple tool calls simultaneously** in one turn.
- Useful when tasks are independent (e.g., get weather for 3 cities at once).
- Reduces latency vs sequential calls.

---

## 12. Extracting Data with LangChain
- Goal: convert unstructured text into structured data.
- create_extraction_chain_pydantic (and modern structured-output patterns) can extract info into a Pydantic schema.
- Provide schema + LLM; model fills fields from text.
- Example: extract person/company name, age, facts from a paragraph.

`python
class Person(BaseModel):
    name: str
    age: int
# chain/model returns validated structured object(s)
`

---

## 13. Query Planning
- For complex user queries with multiple intents/dependencies, parse query into a sequence of sub-queries/steps.
- Helps decide: what to retrieve first, which tool to call, how to combine results.
- Improves handling of multi-hop/multi-part questions.

---

## 14. Creating Few-Shot Prompt Templates
- Few-shot prompting includes a few input-output examples to guide model behavior.
- In LangChain, use FewShotChatMessagePromptTemplate / few-shot prompt templates.

### Two ways to add k-shot examples
1. **Fixed examples**: hardcode a small example set.
2. **Example selector**: dynamically choose examples (e.g., by length/similarity) based on input.

### Formatting examples
- Define an example prompt template (how each example is shown).
- Feed examples + example prompt into few-shot template.
- Combine with system instruction and user input.

### Length-based example selector (concept)
- LengthBasedExampleSelector picks as many examples as fit length budget.
- Prevents prompt from becoming too long.

---

## 15. Limitations with Few-Shot Examples
- **Prompt length/token limit**: too many/long examples can overflow context.
- **Cost/latency**: larger prompts cost more and are slower.
- **Example quality bias**: bad or unrepresentative examples mislead model.
- **Overfitting to examples**: model may copy pattern too literally.
- **Order sensitivity**: example order can affect output.
- **Maintenance**: examples must be kept correct and updated.

---

## 16. Saving and Loading LLM Prompts
- Store prompts as files (not hardcoded) for shareability, versioning, reuse, and environment-specific changes.
- Common formats: **YAML/JSON** (and prompt files supported by LangChain loaders).
- YAML is human-readable data serialization format (key: value).
- Benefit: update prompt without changing application code.

---

## 17. Prompt Chaining
- Combine multiple prompt steps where output of one becomes input of next.
- Used when a single prompt cannot reliably do the whole task.
- Example: generate synopsis -> generate review from synopsis; or character profile -> scene script -> next scene.
- In LCEL/LangChain, chains/runnables can be composed; can mix sync/async and structured outputs.

`python
chain = prompt1 | model | parser | RunnableLambda(next_step) | prompt2 | model
`

---

## 18. Reasoning with Language Agents
- **Reasoning with language agents**: LLM-powered agents understand a problem, analyze info, break tasks into steps, use tools, and decide next actions.
- Agent = LLM (brain) + tools + memory/state + control loop.

### How an agent reasons
1. Understand task
2. Plan steps
3. Act (call tool/API if needed)
4. Observe result
5. Repeat or answer

### Key techniques
- **Chain-of-Thought (CoT)**: step-by-step reasoning before answer (good for math/logic).
- **ReAct (Reason + Act)**: interleaves reasoning with tool actions and observations.
- **Tree-of-Thought (ToT)**: explores multiple possible solution paths and selects best.

| Technique | Main idea | Use |
|---|---|---|
| CoT | Step-by-step reasoning | Math/logic/multi-step QA |
| ReAct | Reasoning + tool actions | Tool-using tasks, dynamic info |
| ToT | Explore multiple branches | Planning/search/creative alternatives |

### LangChain agent components
- **LLM**: reasoning/decision making.
- **Tools**: search, calculator, DB, APIs.
- **Agent executor/control**: runs loop and tool calls.
- **Memory** (optional): conversation/history.

## 19. Quick Exam Points
- LCEL pipe chain: prompt | model | parser.
- Chat roles: system/human/AI.
- Streaming improves responsiveness.
- Output parsers + Pydantic = structured reliable output.
- Function calling: LLM selects function + args; app executes.
- Few-shot: fixed examples vs selector; watch token limits.
- ReAct = reason + act + observe loop.

## 20. Excess / Demo-Specific Content in PPT (not explicitly required)
- Web/dashboard/GitHub/Colab setup links and API-key setup snippets (Cohere/OpenAI/Colab userdata) — environment/demo only.
- Some code examples are vendor-specific (Cohere/OpenAI classes) though concepts are syllabus-relevant.
- Long story-generation prompt-chaining demo has extra implementation detail; exam focus should be the chaining concept and LCEL flow.
- Pydantic/YAML mini data-serialization examples are supportive; know the purpose (saving/loading prompts, structured extraction).
