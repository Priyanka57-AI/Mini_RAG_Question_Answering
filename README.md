# 📚 Mini RAG – PDF Question Answering System

A simple Retrieval-Augmented Generation (RAG) application that allows users to upload PDF documents and ask questions about their content. The system retrieves relevant information from the document and generates answers using a language model.

## 🚀 Features

- Upload PDF documents.
- Extract text from PDF files.
- Split documents into smaller text chunks.
- Generate text embeddings.
- Store embeddings in FAISS vector database.
- Retrieve relevant document information using similarity search.
- Generate answers using FLAN-T5.
- Display retrieved source pages.
- Interactive interface using Gradio.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Google Colab | Development environment |
| PyPDF | PDF text extraction |
| Sentence Transformers | Text embeddings |
| FAISS | Vector database |
| Hugging Face Transformers | Language model |
| FLAN-T5 | Answer generation |
| Gradio | Web interface |
| NumPy | Numerical operations |

## 🧠 RAG Architecture

The application follows a Retrieval-Augmented Generation pipeline.

1. **Document Upload:** User uploads a PDF document.
2. **Text Extraction:** Extract text from PDF pages.
3. **Text Chunking:** Divide extracted text into smaller chunks.
4. **Embedding Generation:** Convert chunks into numerical vectors.
5. **Vector Storage:** Store embeddings in FAISS.
6. **Question Processing:** Convert the user's question into an embedding.
7. **Information Retrieval:** Retrieve the most relevant chunks using similarity search.
8. **Answer Generation:** FLAN-T5 generates an answer using retrieved context.
9. **Response:** Display the generated answer and source page references.

## 📂 Project Structure

```text
Mini-RAG-Question-Answering/
│
├── Mini_RAG_Question_Answering.ipynb
├── README.md
├── requirements.txt
└── .gitignore
```

## 📊 Models Used

### 1. Embedding Model
**all-MiniLM-L6-v2**

Used to convert document chunks and user questions into semantic embeddings.

### 2. Language Model
**google/flan-t5-base**

Used to generate answers based on the retrieved document context.

### 3. Vector Database
**FAISS**

Used for efficient similarity-based retrieval of relevant document chunks.

## ⚙️ Installation and Setup

### Step 1: Clone the repository

```bash
git clone https://github.com/YOUR-USERNAME/Mini-RAG-Question-Answering.git
```

### Step 2: Navigate to the project folder

```bash
cd Mini-RAG-Question-Answering
```

### Step 3: Install dependencies

```bash
pip install -r requirements.txt
```

### Step 4: Open Google Colab

Upload the notebook or open it directly from GitHub.

### Step 5: Run the notebook

Execute all cells in order to load models, process PDF documents, build the vector database, and launch the Gradio application.

## 💬 Example Questions

After uploading a PDF, users can ask:

- What is the main topic of this document?
- Explain the important concepts.
- What are the advantages mentioned?
- Summarize the document.
- What is the conclusion?

## 🎯 Expected Output

The application provides:

- AI-generated answers.
- Relevant retrieved document content.
- Source page references.
- Similarity scores for retrieved chunks.

## 🔮 Future Improvements

- Support multiple PDF documents.
- Add chat history.
- Improve answer accuracy.
- Add OCR support for scanned PDFs.
- Integrate advanced LLMs.
- Add conversation memory.
- Deploy the application online.

## 👨‍💻 Author

**Your Name**

GitHub: https://github.com/Priyanka57-AI

---

⭐ If you find this project useful, consider giving the repository a star!

**Built with Python, FAISS, Hugging Face and Retrieval-Augmented Generation.**
