# 🧠 Mental Health Chatbot 🤖 

A compassionate AI chatbot designed to assist with mental well-being by answering user questions based on uploaded mental health documents (PDFs).  
This project is fully built and runs on **Google Colab**, using **Groq's LLaMA-3.3-70B**, **LangChain**, **ChromaDB**, and **Gradio**.

---

## 📌 Features

- 💬 Conversational chatbot interface (Gradio UI)
- 🧠 Powered by Groq's LLaMA-3.3-70B language model
- 📄 Document-aware chatbot: reads and understands uploaded PDFs
- 🔍 Information retrieval via Chroma vectorstore and HuggingFace embeddings
- ❤️ Empathetic responses via custom LangChain prompt

---

## 🚀 Technologies Used

| Layer           | Technology                                      |
|----------------|--------------------------------------------------|
| LLM             | Groq Cloud API – `llama-3.3-70b-versatile`      |
| Framework       | LangChain                                       |
| Embedding       | HuggingFace - `all-MiniLM-L6-v2`                |
| Vector Store    | ChromaDB                                        |
| PDF Loader      | `PyPDFLoader`                                   |
| UI              | Gradio `ChatInterface`                          |
| Platform        | Google Colab                                    |

---

## ⚙️ How to Run (on Google Colab)

### 👉 Step-by-step:
1. Open the notebook in Google Colab  
2. Install all required packages:
```python
!pip install langchain langchain_groq chromadb sentence-transformers gradio pypdf
```
3. Upload your PDF files to the folder /content/data/:

4. Run all the code cells from top to bottom.

5. The Gradio chatbot UI will appear; start chatting!

## 🔐 API Key Setup
Replace the placeholder in this line with your actual Groq API key:

groq_api_key=""

You can get your key from https://console.groq.com/

## 🧠 Prompt Template
You are a compassionate mental health chatbot. Respond thoughtfully to the following question:

{context}

User: {question}

Chatbot:

## 📝 Example Use Case
Upload a PDF on anxiety, depression, or therapy techniques.
Ask questions like:

    “What are common symptoms of anxiety?”

    “How does cognitive behavioral therapy work?”

Get clear, helpful, document-aware responses from the chatbot.

## 📷 Screenshot
![alt text](image.png)

## ⚠️ Disclaimer
This chatbot is for general mental health education purposes only.

It is not a substitute for professional diagnosis or therapy.

If you are in distress or crisis, please seek help from a licensed mental health professional.

## 🙌 Acknowledgements
LangChain

Groq LLaMA-3.3-70B

ChromaDB

HuggingFace Transformers

Gradio

## Improvements
- Added vectorstore optimization
- Improved prompt engineering
- Enhanced chatbot response accuracy
