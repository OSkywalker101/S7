# Unit V — Retrieval Augmented Generation (RAG) (Exam Notes)

## Syllabus
Key Concepts and Components of RAG, How It Improves Question Answering, RAG Architecture, Building the Retrieval System, Embeddings and Vector Databases for Retrieval in RAG, RAG Data Ingestion Pipeline, RAG Pipeline Implementation (Preprocessing PDF documents, Data Ingestion Pipeline Implementation, Generation Component Implementation), Impact of Text Splitting on RAG, Challenges of Retrieval-Augmented Generation.

---

## 1. Why RAG?
- LLMs are powerful but limited by: **static training knowledge**, possible **hallucinations**, and no access to private/up-to-date data.
- **RAG (Retrieval-Augmented Generation)** combines:
  - **Retrieval**: fetch relevant external documents/chunks.
  - **Generation**: LLM generates answer grounded in retrieved context.
- Instead of relying only on parametric memory, model uses retrieved evidence at query time.

---

## 2. Key Concepts and Components
### Core components
1. **User Query**: question/task from user.
2. **Document Corpus / Knowledge Base**: PDFs, docs, web pages, DB records, etc.
3. **Loader**: reads data from sources.
4. **Text Splitter/Chunker**: breaks documents into manageable chunks.
5. **Embedding Model**: converts text chunks and queries into vectors.
6. **Vector Database / Index**: stores vectors and supports similarity search (FAISS, Chroma, etc.).
7. **Retriever**: finds top-k relevant chunks for a query.
8. **Prompt Builder**: combines query + retrieved context.
9. **LLM (Generator)**: produces final answer using context.
10. **Output/Response**: answer (ideally grounded/cited).

### Key concepts
- **Grounding**: answer based on retrieved evidence.
- **Semantic search**: retrieve by meaning using embeddings, not just keyword match.
- **Top-k retrieval**: return k most similar chunks.
- **Context window**: LLM can only use limited input tokens.

---

## 3. How RAG Improves Question Answering
- **Access to current/private data**: can use latest docs, company PDFs, policies.
- **Better factual grounding**: responses based on retrieved passages.
- **Reduced hallucination** (not eliminated): model has evidence.
- **Domain adaptation without retraining**: update knowledge base instead of fine-tuning model.
- **Transparency**: can show source chunks/pages.
- **Handles document QA** (e.g., chat with PDFs) efficiently.

Example: e-commerce chatbot can retrieve real-time stock/order/shipping info from databases instead of giving generic answers.

---

## 4. RAG Architecture / Standard Workflow
### Indexing (offline/ingestion)
1. Load documents (PDF/HTML/etc.)
2. Clean/normalize text
3. Split into chunks
4. Generate embeddings for chunks
5. Store embeddings + metadata in vector DB

### Query/Generation (online)
1. User asks question
2. Embed the query (same embedding model family/space)
3. Similarity search in vector DB -> retrieve top-k relevant chunks
4. Build prompt: instructions + question + retrieved context
5. LLM generates grounded response
6. Return answer (optionally with sources)

`
Documents -> Load -> Split -> Embed -> Vector DB
                                        |
User Query -> Embed -> Retrieve top-k --+--> Prompt + LLM -> Answer
`

---

## 5. Building the Retrieval System
### Choosing a retrieval model/approach
- **Keyword/sparse retrieval** (TF-IDF/BM25): good for exact terms; may miss semantic matches.
- **Dense retrieval (embeddings)**: captures semantic similarity; needs embedding model + vector index.
- **Hybrid**: combines sparse + dense for better precision/recall.

### Selection factors
- Domain and data size
- Accuracy/latency requirements
- Multilingual needs
- Update frequency / scalability
- Cost and infrastructure

### Retrieval quality depends on
- Chunking strategy
- Embedding model quality
- Metadata (source, page no.)
- k value and similarity metric
- Query formulation

---

## 6. Embeddings and Vector Databases for Retrieval
### Embeddings
- An **embedding** is a numeric vector representation of text (word/sentence/chunk/document) in high-dimensional space.
- Semantically similar texts are placed closer together.
- Examples: Word2Vec/GloVe (word-level), modern sentence/document embedding models (OpenAI, HuggingFace, etc.).

### Similarity
- **Cosine similarity** measures angle between vectors (common for text).
  - closer to 1: more similar
  - 0: orthogonal/unrelated
  - -1: opposite
- Other measures: dot product, Euclidean distance (depends on index/model).

### Vector Databases
- Store embedding vectors + metadata and perform fast similarity search.
- Examples: FAISS, Chroma, Pinecone, Weaviate, etc.
- Use ANN (Approximate Nearest Neighbor) indexes for speed on large collections.

**How they enhance retrieval:** fast retrieval, scalable indexing, metadata filtering, persistent storage.

### FAISS
- **FAISS (Facebook AI Similarity Search)**: library for efficient similarity search/clustering of dense vectors.
- Common flow: create index -> index.add(vectors) -> index.search(query_vector, k).

---

## 7. RAG Data Ingestion Pipeline
Goal: convert raw PDFs/docs into searchable vector index.

1. **Data loading**: read PDF/HTML/docs (PyPDF2, PDFMiner, PyMuPDF, Docling loader, LlamaHub loaders etc.).
2. **Text extraction**: extract textual content from mixed PDF elements.
3. **Cleanup/normalization**: remove noise/artifacts, fix spacing, normalize text.
4. **Handling multiple pages**: keep page metadata; preserve context across pages when needed.
5. **Text splitting/chunking**: split into chunks (CharacterTextSplitter, RecursiveCharacterTextSplitter, token-based).
6. **Embedding generation**: convert chunks to vectors (same model used later for query).
7. **Store in vector DB**: save vectors + chunk text + metadata (source/page/chunk id).

---

## 8. RAG Pipeline Implementation (PDF QA)
### A. Preprocessing PDF documents
- Extract text (PDFMinerLoader/PyPDFLoader/DoclingLoader etc.).
- Each page can become a Document with page_content and metadata.
- Clean and normalize text.

### B. Data ingestion implementation
`python
# 1) Load
from langchain_community.document_loaders import PyPDFLoader
loader = PyPDFLoader("doc.pdf")
documents = loader.load()

# 2) Split
from langchain_text_splitters import RecursiveCharacterTextSplitter
splitter = RecursiveCharacterTextSplitter(chunk_size=500, chunk_overlap=50)
chunks = splitter.split_documents(documents)

# 3) Embed
from langchain_huggingface import HuggingFaceEmbeddings
embedding_model = HuggingFaceEmbeddings(model_name="sentence-transformers/all-MiniLM-L6-v2")

# 4) Store
from langchain_community.vectorstores import FAISS
vector_db = FAISS.from_documents(chunks, embedding_model)
vector_db.save_local("faiss_index")
`

### C. Generation component implementation
1. Embed user query using same embedding model.
2. Retrieve top-k relevant chunks from vector DB.
3. Pass query + retrieved context to LLM via QA chain.

`python
retriever = vector_db.as_retriever(search_kwargs={"k": 3})
# RetrievalQA / LCEL RAG chain: retriever + prompt + llm
`

- **load_qa_chain**: builds QA chain over provided documents.
- **RetrievalQA**: combines retriever + prompt + LLM into end-to-end retrieval QA pipeline.

---

## 9. Impact of Text Splitting on RAG
Chunking strongly affects retrieval precision, context quality, cost, and answer accuracy.

### Splitting by character
- **Pros**: fine-grained control; simple.
- **Cons**: may cut words/sentences mid-way; weak semantic boundaries.

### Splitting by token
- **Pros**: aligns with LLM token limits; efficient model input; better budget control.
- **Cons**: needs tokenizer awareness; may still split semantic units awkwardly.

### Recursive/semantic-aware splitting (practical)
- Split by paragraphs/sentences/then characters with overlap.
- **Chunk overlap** preserves context across boundaries.

### Finding the right balance
- Too small chunks: lose context, retrieval may miss full answer.
- Too large chunks: noisy/irrelevant context, token waste, lower precision.
- Tune: chunk_size, chunk_overlap, splitter type, k, metadata.
- Depends on document type (legal/technical/narrative) and use case (QA/summarization).

---

## 10. Challenges of Retrieval-Augmented Generation
### Retrieval challenges
- **Low precision**: irrelevant chunks retrieved (noise -> hallucination/confusion).
- **Low recall**: relevant chunks missed.
- **Chunking issues**: poor boundaries/size hurts meaning.
- **Embedding mismatch**: weak model/domain mismatch.
- **Scalability/indexing**: large corpora need efficient updates.

### Generation challenges
- **Hallucination**: model adds info not in context.
- **Context integration**: fails to combine multiple chunks correctly.
- **Over-reliance on context**: ignores useful general reasoning or gets trapped by bad context.
- **Prompt/context length limits**: too much retrieved text.

### System/data challenges
- **Data quality/relevance**: noisy, outdated, duplicate, or conflicting docs.
- **Integration complexity**: aligning retriever, prompts, LLM, tools.
- **Latency/cost**: embedding + retrieval + long-context generation.
- **Domain adaptation**: domain terms and knowledge gaps.
- **Evaluation**: need to measure retrieval and generation separately (relevance, faithfulness, answer correctness).

---

## 11. Quick Exam Points
- RAG = Retrieval + Generation (grounded LLM answers).
- Use same embedding space for docs and queries.
- Vector DB stores embeddings for fast similarity search.
- Chunk size/overlap directly impacts answer quality.
- RAG reduces hallucination by providing context but does not fully eliminate it.
- Common stack: Loader -> Splitter -> Embeddings -> Vector DB -> Retriever -> LLM.

## 12. Excess / Outside-Syllabus Notes in PPT (for awareness)
The Unit-5 PPT contains some extra material not explicitly named in syllabus:
- General LLM/NLU/NLG role slides and e-commerce chatbot story (useful intro, but extra).
- Detailed cosine-similarity numeric example (helpful, minor extra).
- HTML loading example (UnstructuredHTMLLoader) (extra; syllabus emphasizes PDF).
- Docling loader example and llamahub/llamaindex mentions (extra tools).
- FAISS numpy mini-demo and install commands (implementation detail).
- Some LangChain class names (load_qa_chain, RetrievalQA) are useful for implementation but can be described generically in exam.
