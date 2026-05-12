# 🧠 RAG-Based Document Question Answering System

This project is a lightweight **Retrieval-Augmented Generation (RAG)** pipeline that allows users to upload PDF documents and ask questions based on their content. It uses **Python**, **Flask**, **FAISS** for vector storage, and **Ollama** for local LLM inference.

---

## 🚀 Features

- 📄 **PDF Upload**: Process and split PDF documents into manageable chunks.
- 🧠 **Semantic Search**: Uses FAISS vector store for efficient document retrieval.
- 🔍 **Embeddings**: Powered by HuggingFace `sentence-transformers`.
- 🤖 **Local LLM**: Answers questions using local models via Ollama (e.g., Mistral).
- 🌐 **Web Interface**: Simple and intuitive UI for uploading and chatting.
- 🐳 **Dockerized**: Ready for containerized deployment.

---

## 🧰 Tech Stack

| Component      | Technology                                     |
|----------------|------------------------------------------------|
| **Frontend**   | HTML5, JavaScript (Flask Templates)            |
| **Backend**    | Flask (Python)                                 |
| **Embeddings** | HuggingFace (via LangChain)                    |
| **Vector Store**| FAISS                                         |
| **LLM**        | Ollama (Mistral)                               |
| **Framework**  | LangChain                                      |
| **Deployment** | Docker                                         |

---

## 🛠️ Installation & Setup

### 1. Prerequisites
- **Python 3.9+**
- **Ollama**: [Download and install Ollama](https://ollama.com/)
- **Mistral Model**: Pull the model by running:
  ```bash
  ollama pull mistral
  ```

### 2. Clone the Repository
```bash
git clone https://github.com/your-username/-RAG-Based-Document-Question-Answering-System-Web--main.git
cd -RAG-Based-Document-Question-Answering-System-Web--main
```

### 3. Set up Python Environment
```bash
# Create a virtual environment
python -m venv venv

# Activate the virtual environment
# On Windows:
.\venv\Scripts\activate
# On Linux/macOS:
source venv/bin/activate

# Install dependencies
pip install -r requirement.txt
```

### 4. Run the Application
```bash
python app.py
```
The app will be available at `http://localhost:5000`.

---

## 🐳 Docker Deployment

To run the application using Docker:

1. **Build the Docker Image**:
   ```bash
   docker build -t rag-app .
   ```

2. **Run the Container**:
   ```bash
   docker run -p 5000:5000 rag-app
   ```

---

## 📁 Project Structure

```text
├── app.py                # Flask backend and API routes
├── rag_chain.py          # Core RAG logic (loading, embedding, retrieval)
├── templates/
│   └── index.html        # Web interface
├── static/               # CSS and JS files
├── uploads/              # Temporary storage for uploaded PDFs
├── requirement.txt       # Python dependencies
├── Dockerfile            # Containerization configuration
└── README.md             # Project documentation
```

---

## ✍️ Usage Example

1. **Upload**: Select a PDF file and click "Upload".
2. **Ask**: Enter a question like *"What is the main conclusion of this document?"*
3. **Answer**: The system retrieves the most relevant context and generates an answer using the Mistral LLM.

---

## 📦 Requirements

- `langchain`
- `langchain-community`
- `pypdf`
- `faiss-cpu`
- `sentence-transformers`
- `flask`
- `flask-cors`
- `torch`

---

## 🤝 Contributing

Feel free to fork this repository and submit pull requests for any improvements or bug fixes.

---

## 📜 License

This project is open-source and available under the [MIT License](LICENSE).
