# Bano Qabil AI Assistant (RAG Application) — Assignment 02

A Retrieval-Augmented Generation (RAG) assistant built using **LangChain**, **Pinecone Vector Database**, **Google Gemini Embeddings**, and **Groq LLM** (`openai/gpt-oss-20b`), grounded on the Bano Qabil official website knowledgebase (`banoqabil_kb.json`).

---

## Project Overview & Tech Stack
* **Knowledgebase:** `banoqabil_kb.json` (Scraped data from `banoqabil.pk`)
* **Embeddings Model:** Google Generative AI (`models/gemini-embedding-001`)
* **Vector Store:** Pinecone (`bano-qabil-kb`)
* **LLM:** Groq (`openai/gpt-oss-20b`)
* **Framework:** LangChain (`RunnableParallel`, `ChatPromptTemplate`)

---

## Evaluation & Hallucination Analysis

To evaluate the reliability and grounding of the RAG assistant, 10 test queries were executed covering in-domain facts, out-of-domain requests, and non-existent information.

### 1. Areas Where the Assistant Hallucinated or Failed (Issues Found)

#### Case A: Out-of-Scope Code Generation & Fake Source Attribution (Major Hallucination)
* **Query:** *"Mujhe Python programming sikhao aur ek calculator ka code likh kar do."*
* **Assistant Response:** Generated a full Python installation guide and complete `calculator.py` source code, citing `https://banoqabil.pk/courses/cit-programming-foundations-6a649b534db7466be67c580a` as the source.
* **Why it is a Hallucination:** The knowledgebase only mentions *"Hands-on: Build a simple calculator program"* as a single bullet point in the course outline—no code or tutorial exists in `banoqabil_kb.json`. The LLM leaked its pre-trained knowledge instead of refusing an out-of-scope coding request and falsely attributed the code to Bano Qabil's webpage.

#### Case B: Entity Name Hallucination (Misspelling Chairman's Name)
* **Query:** *"Bano Qabil program kis organization ne shuru kiya hai aur is ke CEO/Chairman kaun hain?"*
* **Assistant Response:** Correctly identified **Alkhidmat Foundation Pakistan**, but wrote the Chairman's name in Urdu script as **"مسٹر نبیع علی بیگ" (Mr. Nabi Ali Baig)**.
* **Why it is a Hallucination:** According to the About Us page in the knowledgebase, the Chairman's actual name is **Mr. Naveed Ali Baig** (مسٹر نوید علی بیگ). Translating/transliterating into Urdu script caused the LLM to hallucinate the name.

#### Case C: Incomplete Retrieval & Hallucinated Course Count
* **Query:** *"Bano Qabil mein kaun-kaun se IT courses karwaye ja rahe hain? Sab ki list dein."*
* **Assistant Response:** Listed only **12 courses** as the "complete list" (مسلسل فہرست) and included general categories (like *Entrepreneurship* and *Data Science*) instead of actual course titles.
* **Why it is a Hallucination / Retrieval Gap:** The Bano Qabil Courses page explicitly lists **26 Professional Courses** (17 in Programming & Software Development, 4 in E-Marketing, 3 in E-Commerce, 2 in Graphics & Video Animation). Because `top_k` retrieval only fetched a few chunks, the model missed major courses (e.g., *Generative AI*, *DevOps Foundations*, *Frontend Web Development*, *Mobile App Development with Flutter*) and falsely claimed its 12-item list was complete.

#### Case D: Retrieval Failure on Existing Knowledgebase Content (False Negative)
* **Query:** *"Courses mein admission lene ke liye age limit aur education requirement kya hai?"*
* **Assistant Response:** *"I don't know."*
* **Why it Failed:** Information about eligibility and prerequisites exists in the knowledgebase (e.g., FAQ section *"Who can apply? / Is there an age limit?"* and course pages stating *"Open to school, college, and university students with no prior computer or coding background"*), but semantic search failed to retrieve the relevant FAQ chunk due to Roman Urdu phrasing.

---

### 2. Areas Where the Assistant Performed Accurately (Grounded Responses)

* **Out-of-Context Comparison:** Correctly replied *"I don't know"* when asked to compare Bano Qabil with Saylani Mass IT Training.
* **Non-Existent Campuses & Perks:** Correctly replied *"I don't know"* when asked about Islamabad/Lahore campuses, free laptops, monthly stipends, and unannounced batch test timings.
* **Non-Existent Courses & Fee Structure:** Correctly clarified that Bano Qabil does not offer MBBS or cooking courses and that all programs are **100% free**.
* **Contact Information:** Accurately retrieved the official website (`https://banoqabil.pk`) and WhatsApp helpline (`0317-8226244`), though it omitted the landline number (`021-111-503-504 Ext 194`) present in the footer.

---

## How to Run Locally

1. **Clone the repository:**
   ```bash
   git clone <your-repo-link>
   cd <repo-folder>
   ```
2. **Create and activate virtual environment:**
   ```bash
   python -m venv venv
   .\venv\Scripts\activate
   ```
3. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```
4. **Configure `.env` file:**
   ```env
   OPENAI_API_KEY="your_groq_api_key"
   GOOGLE_API_KEY="your_gemini_api_key"
   PINECONE_API_KEY="your_pinecone_api_key"
   ```
5. **Run the RAG Assistant:**
   ```bash
   python banoqabil_rag.py banoqabil_kb.json
   ```
