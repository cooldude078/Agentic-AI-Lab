# Agentic AI - Learning in Public

This repository documents my journey of learning **Agentic AI from scratch**.

I am actively writing code, building practical workflows, and sharing the concepts I learn as I go. Each notebook is a small hands-on step toward understanding how intelligent systems can plan, use tools, maintain state, and execute multi-step tasks.

If you are a recruiter or hiring manager, I hope this repository gives you a transparent view of:

- How I learn and apply new technologies
- The fundamentals of Agentic AI and LangGraph that I understand
- The workflows I have built
- The skills I am continuing to develop
- My long-term interest in contributing to real-world AI systems

> **Note:** This is a learning repository, not a claim that every implementation is production-ready. I will continue improving the examples and adding more advanced projects as I learn.

## Why This Repository Exists

I started this repository to learn by building instead of only watching tutorials or reading theory. The notebooks here help me turn concepts into working examples and create a visible record of my progress.

I am particularly interested in:

- Building AI applications with practical value
- Designing workflows for LLM-based systems
- Understanding agent behavior, tools, memory, and orchestration
- Writing clean Python code
- Learning how AI systems can be improved for reliability and production use

## A Note to Recruiters

If my learning path, curiosity, and work match the needs of your team, I would be excited to discuss opportunities with you.

I bring enthusiasm for continuous learning, a willingness to improve through feedback, and a strong motivation to contribute to AI products and engineering teams. I am looking for opportunities where I can learn from experienced professionals and eventually add meaningful value to the organization.

## Technologies in This Repository

- **Python 3.13+**
- **LangChain**
- **LangGraph**
- **LangChain OpenAI**
- **Pydantic**
- **TypedDict**
- **Jupyter Notebooks**
- **uv** for dependency and project management
- **dotenv** for environment variable management

## What I Have Learned So Far

### Agentic AI Fundamentals

- Understanding what Agentic AI is and how it differs from a simple LLM call
- Breaking an application into states, nodes, and edges
- Using graphs to control workflow execution
- Moving data through a workflow with shared state
- Designing sequential, parallel, conditional, and iterative workflows

### LangGraph Concepts

- Creating a `StateGraph`
- Defining application state with `TypedDict`
- Adding and connecting nodes
- Setting entry points
- Compiling and invoking graphs
- Using conditional routing
- Building workflows that repeat until a desired result is reached
- Using an `InMemorySaver` checkpointer to persist graph state
- Organizing conversations and workflow runs with thread-specific `thread_id` values
- Inspecting the current state and state history of a workflow

### LLM and Output Design

- Calling LLMs from Python
- Creating prompt chains
- Returning structured data with Pydantic models
- Using typed fields and `Literal` values
- Designing prompts for classification and content generation
- Connecting one LLM result to the next step in a workflow

## Repository Projects

| Notebook | Learning Goal | Concepts Practiced |
| --- | --- | --- |
| [`0_intro.ipynb`](0_intro.ipynb) | Introduction to Agentic AI | Core characteristics and high-level concepts |
| [`1_Langgraph.ipynb`](1_Langgraph.ipynb) | Introduction to LangGraph | Workflows, graphs, nodes, edges, and state |
| [`2_bmi_workflow.ipynb`](2_bmi_workflow.ipynb) | BMI workflow | Sequential nodes and shared state |
| [`3_simple_llm_workflow.ipynb`](3_simple_llm_workflow.ipynb) | Basic LLM workflow | Connecting prompts and model calls to a graph |
| [`4_prompt_chain.ipynb`](4_prompt_chain.ipynb) | Prompt chaining | Sequential prompt execution |
| [`5_batsman_workflow.ipynb`](5_batsman_workflow.ipynb) | Batsman statistics workflow | Parallel workflow execution |
| [`6_UPSC_essay_workflow.ipynb`](6_UPSC_essay_workflow.ipynb) | Essay evaluation workflow | Parallel evaluation of multiple criteria |
| [`7_quadratic_workflow.ipynb`](7_quadratic_workflow.ipynb) | Quadratic equation workflow | Conditional workflow routing |
| [`8_review_reply_workflow.ipynb`](8_review_reply_workflow.ipynb) | Customer review responder | Sentiment and issue classification, conditional responses |
| [`9_X_post_Generator.ipynb`](9_X_post_Generator.ipynb) | Social post generator | Iterative generation and refinement |
| [`10_basic_chatbot.ipynb`](10_basic_chatbot.ipynb) | Basic chatbot using LangGraph | Conversation state, message history, chat nodes, and graph execution |
| [`11_persisitance.ipynb`](11_persisitance.ipynb) | LangGraph persistence | In-memory checkpointers, thread IDs, current state, and state history |

## Today's Implementation - December 24, 2026

The latest notebook, [`11_persisitance.ipynb`](11_persisitance.ipynb), demonstrates how to preserve and inspect LangGraph workflow state:

- Defines a typed joke workflow state containing `topic`, `joke`, and `explain`
- Uses separate nodes to generate a joke and explain it
- Compiles the graph with `InMemorySaver`
- Uses `configurable.thread_id` to keep independent state for each workflow thread
- Invokes multiple conversations under separate thread IDs
- Checks the active state with `get_state()` and reviews previous transitions with `get_state_history()`

This adds the first persistence example to the repository and shows the difference between a stateless graph run and a stateful workflow that can resume or be inspected by thread.

## Running the Project

### Prerequisites

- Python 3.13 or later
- [uv](https://docs.astral.sh/uv/)
- An API key for the LLM provider used in the notebooks

### Setup

```bash
# Install project dependencies
uv sync

# Start Jupyter
uv run jupyter notebook
```

Create a local `.env` file and add the required API key:

```env
OPENAI_API_KEY=your_api_key_here
```

For Jupyter Notebook support:

```bash
uv run python -m ipykernel install --user --name agentic-ai
uv run jupyter notebook
```

Open an individual notebook and run the cells in order. API usage may incur provider charges.

## Planned Learning Roadmap

The repository will continue to grow. Areas I plan to learn and add next include:

- Tool calling and external API integration
- Memory for short-term and long-term context
- ReAct and planning patterns
- Human-in-the-loop workflows
- Retrieval-Augmented Generation (RAG)
- Vector databases and semantic search
- Multi-agent collaboration
- Agent evaluation and observability
- Streaming responses
- Error handling and retries
- Guardrails and secure tool execution
- FastAPI or backend integration
- Deployment and monitoring
- End-to-end portfolio projects

## Learning Principles

- Learn through implementation
- Build small projects before advanced projects
- Review and improve previous work
- Prefer working examples that are easy to understand
- Document both successes and lessons
- Keep learning and share progress consistently

## Repository Structure

```text
.
├── 0_intro.ipynb
├── 1_Langgraph.ipynb
├── 2_bmi_workflow.ipynb
├── 3_simple_llm_workflow.ipynb
├── 4_prompt_chain.ipynb
├── 5_batsman_workflow.ipynb
├── 6_UPSC_essay_workflow.ipynb
├── 7_quadratic_workflow.ipynb
├── 8_review_reply_workflow.ipynb
├── 9_X_post_Generator.ipynb
├── 10_basic_chatbot.ipynb
├── 11_persisitance.ipynb
├── pyproject.toml
├── uv.lock
└── src/
    └── agentic_ai/
```

## Security and API Keys

Never commit API keys or secrets to this repository. Use a local `.env` file and ensure secret files are included in `.gitignore`.

## Connect

Thank you for visiting my learning journey. If you would like to discuss my work, suggest improvements, or explore an opportunity to work together, please connect with me through the contact or profile information on GitHub.
