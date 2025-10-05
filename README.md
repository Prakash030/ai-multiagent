# 🧠 Multi-Agent AI Researcher

A **Streamlit-based application** that leverages a coordinated team of AI agents to research, analyze, and summarize trending stories and user data from **HackerNews**. Each agent specializes in a specific role such as fetching top stories, reading articles, and conducting web searches — working together to produce comprehensive insights, blogs, reports, and social content.

---

## 🚀 Features

- **Multi-Agent Collaboration:** Combines multiple specialized AI agents that communicate and coordinate effectively.
- **HackerNews Integration:** Fetches top stories, user information, and trending discussions directly from the HackerNews API.
- **Intelligent Web Research:** Uses DuckDuckGo Search to expand insights with fresh, real-world data.
- **Automated Content Generation:** Generates detailed summaries, reports, or blog-style content.
- **Article Extraction:** Reads and summarizes articles directly from URLs using Newspaper4k tools.
- **Interactive UI:** Built using Streamlit for seamless interaction and real-time outputs.

---

## 🧩 Architecture Overview

### 🔹 Agents

1. **HackerNews Researcher**
   - Retrieves trending stories, comments, and user details from HackerNews.
   - Identifies patterns in story popularity and engagement.

2. **Web Searcher**
   - Uses DuckDuckGo to search the internet for additional context and background information.
   - Adds current and relevant details to the research findings.

3. **Article Reader**
   - Extracts and summarizes full articles from HackerNews story URLs.
   - Delivers concise summaries with key takeaways and factual highlights.

These agents are orchestrated under the **HackerNews Team**, which manages communication and ensures task coordination to produce a single, unified report.

---

## ⚙️ How It Works

1. **Input a Research Query:**  
   The user provides a keyword, topic, or question related to HackerNews stories or users.

2. **Agent Coordination:**  
   The HackerNews Team follows a structured process:
   - Searches HackerNews for relevant stories.  
   - Extracts story URLs and passes them to the Article Reader for detailed analysis.  
   - Engages the Web Searcher to gather extra context and information.  
   - Consolidates all findings into a final research summary.

3. **Output Generation:**  
   The system produces an engaging summary in Markdown format, including a **title**, **overview**, and **reference links**.

---

## 🧰 Tech Stack

- **Frontend:** Streamlit  
- **AI Models:** GPT-4o / Llama 3.2 via OpenAI & Ollama  
- **Libraries:**  
  - `agno` (for Agent & Team architecture)  
  - `DuckDuckGoTools`, `HackerNewsTools`, `Newspaper4kTools`  
  - `pydantic`, `os`, `typing`

---

## 💻 Installation Guide

1. **Clone the Repository**
   ```bash
   git clone https://github.com/Shubhamsaboo/awesome-llm-apps.git
   cd advanced_ai_agents/multi_agent_apps/multi_agent_researcher
   ```

2. **Install Dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Get an API Key**
   - Sign up for an [OpenAI account](https://platform.openai.com/) (or use Ollama locally).
   - Copy your API key and have it ready.

4. **Run the Streamlit App**
   ```bash
   streamlit run research_agent.py
   ```

5. **Use the Interface**
   - Enter your API key in the text box.
   - Provide a query such as “Top AI startups on HackerNews” or “Recent developer trends.”
   - Wait for the agents to collaborate and generate your detailed research output.

---

## 🧠 Example Workflow

```
Query: "Top discussions about LLMs on HackerNews"

→ HackerNews Researcher fetches the most discussed posts about LLMs.  
→ Article Reader summarizes their content.  
→ Web Searcher supplements insights with recent articles and sources.  
→ Final report includes summary, takeaways, and links.
```

---

## 🧾 Sample Output Format

**Title:** The Rise of LLM Discussions on HackerNews  
**Summary:**  
AI researchers and developers are actively engaging in discussions around Large Language Models (LLMs), exploring their practical applications, risks, and ethics. Recent posts highlight advancements in reasoning capabilities and agent-based automation.  
**References:**  
- [HackerNews Post](https://news.ycombinator.com/)  
- [External Article](https://duckduckgo.com/)  

---