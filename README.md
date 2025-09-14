# 🩺 Medical Assistant – NLP RAG Project  

## 📌 Overview  
The Medical Assistant project applies **Retrieval-Augmented Generation (RAG)** to enhance healthcare decision-making by providing quick, reliable, and context-grounded answers to medical queries. Using the **Merck Manual (4,000+ pages)** as the knowledge base, this prototype addresses the challenge of information overload in the medical field by combining document retrieval with generative AI.  

---

## 🎯 Objectives  
- Develop an AI-powered assistant to support healthcare professionals  
- Retrieve relevant medical knowledge from trusted sources (Merck Manual)  
- Provide accurate and grounded responses to clinical questions  
- Evaluate RAG outputs on **groundedness** and **relevance**  
- Demonstrate feasibility of integrating RAG into medical decision-making systems  

---

## 📂 Dataset  
⚠️ *Dataset not included due to university policy*  
- Knowledge base used: **Merck Manuals (PDF, 4,000+ pages, 23 sections)**  
- The notebook processes PDFs into chunks with embeddings for retrieval  

---

## 🛠️ Tech Stack / Libraries  
- **Python**  
- **LangChain** – RAG pipeline orchestration  
- **SentenceTransformers / OpenAI Embeddings** – vector representations  
- **ChromaDB** – vector store for similarity search  
- **PyMuPDF** – PDF parsing and text extraction  
- **tiktoken** – token management for chunking  
- **Pandas / NumPy** – data handling  
- **Matplotlib / Seaborn** – visualization  

---

## 📊 Key Steps  
1. **Data Preprocessing:** PDF cleaning, chunking, and embedding generation  
2. **Vector Store:** Stored embeddings in **ChromaDB** for efficient retrieval  
3. **RAG Pipeline:** Combined retriever, prompt design, and generative model  
4. **Evaluation:** Measured groundedness and relevance scores across clinical queries  
5. **Insights:** Identified gaps in critical care coverage and strong performance on diagnostics  

---

## 🧪 Sample Queries  
- *Diagnostic Assistance:* "What are the common symptoms and treatments for pulmonary embolism?"  
- *Drug Information:* "Can you provide trade names of medications used for treating hypertension?"  
- *Treatment Plans:* "What are first-line options for managing rheumatoid arthritis?"  
- *Specialty Knowledge:* "What are diagnostic steps for suspected endocrine disorders?"  
- *Critical Care:* "What is the protocol for managing sepsis in a critical care unit?"  

---

## 📊 Actionable Insights  
1. **High Accuracy on Core Medical Queries** – Delivered grounded answers (4/5+) on 4 out of 5 queries  
2. **Gap in Sepsis Protocol Retrieval** – No relevant documents retrieved, indicating retrieval limits  
3. **Strong Groundedness** – Achieved a perfect score (5/5) for brain injury treatment query  
4. **Balanced Relevance** – Maintained consistent 4/5 scores across valid responses  

---

## 💼 Business Recommendations  
1. **Enhance Retrieval Coverage** for critical topics like sepsis protocols (better chunking, embeddings)  
2. **Deploy RAG Assistant in Diagnostics** for outpatient and primary care workflows  
3. **Integrate Feedback Loops** for low-retrieval cases to improve trustworthiness  
4. **Continuous Monitoring** of groundedness and relevance scores for refinement  
5. **Add Clinical Validation Layer** before real-world deployment to ensure safety  

---

## 📈 Evaluation Example  
- Similarity scores distribution guided the selection of a **0.65 threshold** in the retriever to filter low-relevance documents while retaining contextually strong information.  
- This improved overall answer quality and alignment with source material.  
