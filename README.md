## What is Medichat?

Medichat lets users upload PDFs or text-based medical documents and then ask questions related to the content.
It builds embeddings from the uploaded files, retrieves relevant sections, and generates an answer using an LLM.

**Demo:** https://medichatpro.streamlit.app/
---

## Setup

```bash
git clone https://github.com/ThePCSahu/medichat_rag_streamlit.git
cd medichat_rag_streamlit
pip install -r requirements.txt
streamlit run main.py
```

---

## How It Works

- User uploads medical document(s)
- Content is extracted (PDF/text)
- Text is chunked using a LangChain splitter
- Embeddings are generated
- A FAISS vector index is created in memory
- Queries retrieve the most relevant chunks
- The LLM generates a response based on those chunks
