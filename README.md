# 🚀 RAG AI Chatbot using n8n + OpenAI + Pinecone

## 📌 Overview
This project is an end-to-end **Retrieval-Augmented Generation (RAG) system** built using n8n.

It automatically ingests documents from Google Drive, processes and stores them in a vector database (Pinecone), and allows users to query the data through an AI-powered chatbot.

---

## ⚙️ Features
- 📂 Automated document ingestion from Google Drive  
- ✂️ Text chunking using recursive character splitter  
- 🧠 OpenAI embeddings generation  
- 🗄️ Vector storage using Pinecone  
- 🤖 AI chatbot powered by OpenAI  
- 🔍 Context-aware responses using vector search  

---

## 🧠 Tech Stack
- **n8n** – workflow automation  
- **OpenAI** – embeddings + LLM  
- **Pinecone** – vector database  

---

## 🔄 Workflow Architecture

### 📥 Ingestion Pipeline
1. Google Drive Trigger  
2. Download File  
3. Text Splitting  
4. Generate Embeddings (OpenAI)  
5. Store in Pinecone  

### 💬 Chatbot Pipeline
1. User Query  
2. AI Agent  
3. Retrieve relevant context from Pinecone  
4. Generate response using OpenAI  

---

## 📸 Screenshots

### RAG Pipeline
<img width="1104" height="759" alt="image" src="https://github.com/user-attachments/assets/45473021-948b-4c35-a8c2-774ab4db885d" />


### Chatbot Interface
<img width="942" height="778" alt="image" src="https://github.com/user-attachments/assets/80d490aa-f9c2-47dd-a0a8-25bc73438772" />


---

## 📂 How to Use

1. Import the workflow file into n8n:
   
2. Configure credentials:
- OpenAI API Key  
- Pinecone API Key  

3. Set up Pinecone:
- Create an index with dimension = 1536  
- Use correct namespace  

4. Execute workflow  

---

## 💡 Use Cases
- Customer support automation  
- Internal knowledge base chatbot  
- Document search assistant  
- Business AI assistant  

---

## 🚧 Future Improvements
- Add memory to chatbot  
- Support multiple documents & namespaces  
- Deploy as API / web app  
- Improve retrieval accuracy  

---

## 🙌 Acknowledgements
Built as part of learning and experimenting with AI agents and RAG systems.
