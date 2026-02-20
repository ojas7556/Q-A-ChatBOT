# 🤖 Gen-AI Q&A Chatbot

A simple Generative AI question-answer chatbot built using **LangChain, OpenAI, and Streamlit**.
The application demonstrates the core Gen-AI pipeline — prompt templating, model invocation, and response parsing — wrapped inside an interactive web interface.

👉 **Live App:** https://openai-1-chatbot.streamlit.app/

---

## 🚀 Features

* Interactive Streamlit chatbot UI
* Prompt template–based query handling
* Chat-based OpenAI language model integration
* Clean LangChain pipeline using LCEL (`prompt → llm → parser`)
* Environment-based API key management
* Deployable architecture for cloud hosting

---

## 🧠 Project Architecture

```
User Input → Prompt Template → ChatOpenAI → Output Parser → Response
```

### Components

* **Prompt Template** — Defines assistant behavior and formats user query
* **ChatOpenAI** — Generates answers using an LLM
* **StrOutputParser** — Converts model output into plain text
* **Streamlit UI** — Handles user interaction

---

## 🛠️ Tech Stack

* Python
* Streamlit
* LangChain
* OpenAI API
* Python-dotenv

---

## ⚙️ Installation & Setup

### 1️⃣ Clone repository

```bash
git clone https://github.com/ojas7556/Q-A-ChatBOT.git
cd Q-A-ChatBOT
```

### 2️⃣ Create virtual environment

```bash
python -m venv venv
venv\Scripts\activate
```

### 3️⃣ Install dependencies

```bash
pip install -r requirements.txt
```

### 4️⃣ Add environment variables

Create a `.env` file:

```
OPENAI_API_KEY=your_key
LANGCHAIN_API_KEY=your_key
```

### 5️⃣ Run application

```bash
streamlit run app.py
```

---

## 🌐 Deployment

The app is deployed on **Streamlit Community Cloud**.
Secrets are managed using Streamlit’s built-in secrets manager instead of `.env`.

---

## 📌 Learning Outcomes

* Understanding prompt templating in Gen-AI apps
* Building LCEL pipelines in LangChain
* Managing environment variables securely
* Deploying AI apps to the cloud
* Structuring reproducible Gen-AI projects

---

## 🔮 Future Improvements

* Chat history memory
* Retrieval-Augmented Generation (RAG) integration
* Multi-agent workflows
* Streaming responses
* UI enhancements

---

## 👨‍💻 Author

**Ojas Wankhede**
B.Tech Computer Science Student | AI & Gen-AI Enthusiast

---

⭐ If you found this useful, consider starring the repository.
