# 🤖 Chat With YouTube – AI-Powered Video Chatbot  

![Python](https://img.shields.io/badge/Python-3.9%2B-blue.svg)
![LangChain](https://img.shields.io/badge/LangChain-Framework-orange)
![FAISS](https://img.shields.io/badge/FAISS-Vector%20Search-success)
![OpenAI](https://img.shields.io/badge/OpenAI-Embeddings%20%2B%20LLM-412991.svg)
![License](https://img.shields.io/badge/License-MIT-green.svg)

An **AI-powered chatbot** that lets you **chat with YouTube videos** 🎥  
Skip the long watch — just ask questions in natural language and get **instant, transcript-based answers** powered by **LangChain, FAISS, and OpenAI LLMs**.

---

## ✨ Features

✅ **Automatic transcript extraction** from YouTube videos  
✅ **Chunking and embedding** transcripts for efficient retrieval  
✅ **Semantic search** with FAISS vector store  
✅ **OpenAI Embeddings + GPT Models** for intelligent answers  
✅ **Optional video metadata** (title, channel, description)  
✅ **Ask for summaries, explanations, or key takeaways** instantly  

---

## 🧠 How It Works

1. 🎬 Extracts video transcript via **YouTube Transcript API** or **LangChain’s `YoutubeLoader`**  
2. 🧩 Splits transcript into chunks and converts them into embeddings  
3. 🧭 Stores embeddings in a **FAISS** vector database for semantic similarity search  
4. 🗣️ Answers user queries using **OpenAI LLMs**, retrieving the most relevant transcript chunks  

---

## 🛠️ Tech Stack

| Component | Purpose |
|------------|----------|
| 🦜 [LangChain](https://python.langchain.com/) | LLM orchestration & prompt management |
| 🧠 [FAISS](https://github.com/facebookresearch/faiss) | Efficient similarity search |
| 📺 [YouTube Transcript API](https://pypi.org/project/youtube-transcript-api/) | Fetches transcripts |
| 💬 [OpenAI API](https://platform.openai.com/docs/) | Embeddings + LLM (ChatGPT) |
| ⚙️ Python | Backend scripting |

---

## 🚀 Getting Started


