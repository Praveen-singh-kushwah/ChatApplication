created a simple chat application , 

tech stack : streamlit , langgraph , langchain , langchain_groq

Set `GROQ_API_KEY` in your environment before starting the app. In PowerShell:

```powershell
$env:GROQ_API_KEY = "your_groq_api_key"
streamlit run streamlit_frontend.py
```

The `.env` file is ignored by Git, but is not loaded automatically.
    