# 🤖 LangChain Tool Calling Demo (Multiply Tool)

This project demonstrates how to use **LangChain tools with OpenAI LLMs** to perform real-world tasks using **tool calling**.

---

## 📌 Overview

In this project, we create a custom tool (`multiply`) and bind it with a language model.
The LLM intelligently decides when to call the tool to perform calculations.

---

## ⚙️ Technologies Used

* Python 🐍
* LangChain
* OpenAI (ChatOpenAI)
* Tool Calling (Function Calling)

---

## 🔧 Features

* Create custom tool using `@tool` decorator
* Bind tools with LLM
* Enable LLM to call external functions
* Execute tool dynamically based on user query

---

## 🧠 How It Works

1. Define a tool:

```python
@tool
def multiply(a: int, b: int) -> int:
    return a * b
```

2. Bind tool with LLM:

```python
llm_with_tools = llm.bind_tools([multiply])
```

3. Send query:

```python
"can you multiply 3 with 1000"
```

4. LLM:

* Detects need for calculation
* Calls the tool
* Returns result

---

## ▶️ Example Output

Input:

```
can you multiply 3 with 1000
```

Output:

```
3000
```

---

## 🚀 Installation

```bash
pip install langchain-openai langchain-core requests
```

---

## 🔑 Setup

Set your OpenAI API key:

```python
import os
os.environ["OPENAI_API_KEY"] = "your_api_key_here"
```

⚠️ Do not expose your API key in public repositories.

---

## 📚 Learning Outcome

* Understanding tool/function calling in LangChain
* How LLMs interact with external functions
* Building intelligent AI workflows

---

## 📌 Future Improvements

* Add multiple tools (calculator, search, APIs)
* Build multi-step AI agents
* Integrate with LangGraph for workflows

---

## ⭐ If you found this useful

Give this repository a star ⭐
