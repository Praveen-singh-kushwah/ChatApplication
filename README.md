# LangGraph Chat Application

A simple chat application built with Streamlit, LangGraph, LangChain, and Groq.

## Setup

Set `GROQ_API_KEY` in your environment, or add it to a `.env` file in the project
directory. The backend loads `.env` automatically. In PowerShell, you can start
the app with:

```powershell
$env:GROQ_API_KEY = "your_groq_api_key"
streamlit run streamlit_frontend.py
```

## Chat history

Use **New chat** to start a conversation and select a conversation from the
sidebar to revisit it. A new conversation has no saved messages yet, so opening
it displays an empty chat. Once messages are sent, they are loaded and displayed
when that conversation is selected.

Conversation checkpoints and the sidebar's conversation list are kept in
memory; they are not persisted across app restarts.
