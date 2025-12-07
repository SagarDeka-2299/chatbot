## Chatbot with LangGraph, LangChain and OpenAI

A minimal, stateful chatbot built using **LangGraph**, **LangChain**, and the **OpenAI API**, with support for **persistent message storage** and **multiple conversation threads**.

LangGraph here is used purely as a **message-processing pipeline**—a clean way to define how messages move through the system (parsing, LLM call, storage, output). LangChain handles the model interface, and OpenAI powers the actual responses. All messages are stored in a persistent backend, enabling thread switching, long-running conversations, and consistent historical context.

### Features

* Persistent message store
* Multiple conversation threads with full history
* Message-pipeline graph (not dialogue flow logic)
* LangChain + OpenAI integration
* Simple, extendable architecture

### Running

```
uv run main.py
```

![alt text](<demo.png>)