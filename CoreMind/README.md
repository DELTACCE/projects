# LifeOS — Autonomous Goal Execution Agent

## Team Name
CoreMind

## Team Members
- Godwin Thomas
- Raphel Joshy
- Sneha T Shine

## Problem Statement
People often have important long-term goals — such as studying abroad, starting a business, preparing for an exam, or planning a major career move — but struggle to convert these goals into consistent actions. Existing productivity and AI tools generally provide static plans, reminders, or answers, requiring users to manually research information, organize tasks, monitor deadlines, and adjust their plans when situations change.

The problem is the absence of an intelligent system that can understand a high-level goal, autonomously break it into tasks, execute appropriate actions using external tools, remember progress, detect changes or obstacles, and continuously adapt the plan until the goal is achieved.

## Solution
LifeOS is an AI-powered autonomous agent designed to help users achieve complex, long-term goals by transforming them into actionable plans and continuously managing their progress. Unlike traditional AI assistants that mainly provide information or suggestions, LifeOS can plan, execute, monitor, and adapt tasks using external tools and services. The agent understands a user's goal, researches relevant information, creates a personalized roadmap, tracks deadlines and progress, identifies obstacles, and dynamically replans when circumstances change. By combining AI reasoning, tool integration, memory, and continuous feedback, LifeOS acts as a personal autonomous operations manager that helps users move from simply having goals to actually achieving them.

## Features
- **Goal decomposition** — breaks a high-level goal (e.g. "study abroad by next fall") into an ordered set of concrete sub-tasks, not a single LLM response.
- **Autonomous research** — uses a web search tool to gather up-to-date information relevant to each sub-task (deadlines, requirements, costs, etc.).
- **Code execution tool** — runs calculations, data processing, or scheduling logic (e.g. computing timelines, budgets, comparisons) rather than guessing numbers.
- **Progress tracking & memory** — persists goal state, completed tasks, and roadmap across sessions so the agent doesn't start from zero each time.
- **Obstacle detection & replanning** — checks progress against the plan, flags missed deadlines or blockers, and dynamically revises the roadmap.
- **Verifiable output** — every run produces a checkable result (updated roadmap, task status, evidence from tool calls) rather than a plausible-sounding answer.
- **Transparent reasoning trace** — every planning and tool-call step is logged/exposed so judges can inspect exactly how the agent reached its output.

## Agent Workflow / Flowchart
```
User goal (input)
        │
        ▼
Planner (LangGraph + Groq LLM)
  — decomposes goal into sub-tasks
        │
        ▼
Tool execution (ReAct loop)
  — web search, code execution, task tracker
        │
        ▼
Memory store
  — short-term run state + long-term progress DB
        │
        ├──► Adapt / replan on obstacle → back to Planner
        │
        ▼
Verified result + progress report (output)
```
*(See attached architecture diagram / image for the visual version.)*

### Agent Architecture Diagram

![LifeOS Agent Architecture](assets/agent_architecture.png)


## Agent Architecture
- **LLM:** Groq — `openai/gpt-oss-120b`
- **Agent framework:** LangGraph (state-graph orchestration for planning, tool calls, and looping)
- **Reasoning approach:** Plan-and-execute at the top level (goal → ordered sub-tasks), with a ReAct-style loop (reason → act → observe) inside each sub-task for tool use
- **Tools / functions the agent can call:**
  1. **Web search** — retrieves current, real-world information needed to plan or verify a sub-task
  2. **Code execution** — performs calculations, scheduling/timeline logic, and data processing
  3. **Task tracker (read/write)** — creates, updates, and queries the user's goal roadmap and task status
- **Memory:**
  - *Short-term:* LangGraph's run/session state (conversation + current plan context)
  - *Long-term:* a persistent store (JSON file / SQLite) holding the goal, roadmap, task history, and progress across sessions
- **RAG:** Not used in the current design — the agent relies on live web search rather than a static retrieval corpus. (May be added later to retrieve from the user's own uploaded documents, e.g. a syllabus or business plan.)
- **Input → Output flow:** User states a high-level goal → Planner decomposes it into sub-tasks → agent executes each sub-task via the tool loop → results are written to memory → agent checks progress against the goal and replans if an obstacle is detected → agent returns a verified result and progress report to the user.

## Tech Stack
- **Frontend:** _TBD_
- **Backend:** _TBD_
- **AI / LLM:** Groq — `openai/gpt-oss-120b`
- **Agent Framework:** LangGraph
- **Tools / APIs:** Web search API, code execution sandbox, task tracker (internal)
- **Database:** SQLite / JSON file store (long-term memory)

## Setup / How to Run
```bash
# Clone the repo (already forked)
git clone https://github.com/<your-username>/projects.git
cd projects/CoreMind

# Install dependencies (once requirements.txt / package.json exists)
pip install -r requirements.txt

# Set environment variables
export GROQ_API_KEY=your_key_here

# Run the agent
python main.py
```
> Required environment variables: `GROQ_API_KEY` (Groq API key for `openai/gpt-oss-120b`). Do not commit API keys — document them here only.

## Repository Link
_(Optional — add once available)_

## Demo Link
_(Optional — add once available)_