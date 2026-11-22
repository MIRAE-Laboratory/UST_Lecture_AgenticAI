## Slide: Title
- type: title
- title: Memory and Retrieval-Augmented Generation
- subtitle: Vector Databases — How AI Remembers Across Sessions

> Week 12 of Phase 3: Management & Reliability (Weeks 9-12)

=====

## Slide: Contents
- type: cards
- title: Contents
- subtitle: Lecture, Practice, and Discussion for Week 12

- card(blue, 📖): 1. Lecture
  - The memory problem — LLMs forget after every call
  - Embeddings, vector databases, and similarity search — explained simply
  - The RAG pattern: retrieve → augment → generate

- card(green, 💻): 2. Practice
  - Build a vector memory over bundled sample papers — fully standalone
  - Ask a question → see the top N most relevant chunks with similarity scores

- card(orange, 🗣️): 3. Discussion
  - Week 11 — Is "teaching" AI a new form of mentorship?
  - The class largely rejects the metaphor — what's the better frame?

=====

# Part 1: Lecture

## Slide: Lecture
- type: title
- title: Part 1: **Lecture**
- subtitle: Long-Term Context with Vector Databases

=====

## Slide: The Memory Problem
- type: cards
- title: The **Memory Problem** — LLMs Forget Everything

- card(red, 🧠): What Today's LLM Knows
  - Only what was in its training data (months/years old)
  - Only what you put in the current prompt
  - **Nothing about your previous conversations**
  - **Nothing about YOUR documents** unless you paste them in

- card(orange, 📝): What This Means in Practice
  - You build an agent → it works in this session
  - Tomorrow you ask "what did we figure out yesterday?" → it has no idea
  - You upload 100 papers → it can read 1-2 at a time
  - There's no built-in "remember this for next time"

- card(green, 🎯): Today's Goal
  - Give the LLM a **searchable memory** of your documents
  - It can pull in the relevant parts when needed
  - Without you having to paste everything every time

=====

## Slide: The Naive Fix Fails
- type: cards
- title: The Naive Fix — **Just Paste Everything**

- card(blue, 🤔): Why Not Just Include All Papers?
  - "Just paste all 100 papers into the prompt every time"
  - Simple — model gets full context

- card(red, ❌): Why It Doesn't Work
  - **Cost**: pasting 100 papers per call costs 100x more tokens
  - **Latency**: 200,000-token prompts are slow
  - **Context limit**: even the biggest models cap around 1-2 million tokens
  - **Signal vs noise**: model gets lost in 100 papers; needs the RIGHT 2-3

- card(green, 💡): The Better Idea
  - Find the **relevant 2-3 papers** for the current question
  - Paste only those into the prompt
  - But how do we know what's relevant without reading everything?

=====

## Slide: What is an Embedding
- type: cards
- title: What is an **Embedding**?
- subtitle: The single most important concept this week

- card(blue, 🔢): The Idea
  - An embedding turns text into a **list of numbers** (typically 768 or 1024 numbers)
  - Each number represents some hidden aspect of the text's meaning
  - You don't read these numbers — but the computer can compare them

- card(green, 🪞): Why It Helps
  - Two texts with **similar meaning** get **similar number lists**
  - Two unrelated texts get **very different** number lists
  - So "compare meanings" becomes "compare lists of numbers" — fast and easy

- card(orange, 📝): Concrete Example
  - "What is a transformer in AI?" → `[0.12, -0.85, 0.34, ...]`
  - "Explain the attention mechanism" → `[0.15, -0.81, 0.31, ...]` (close!)
  - "How do I make kimchi?" → `[-0.67, 0.42, -0.91, ...]` (far away)
  - The math: just numerical distance between these lists

=====

## Slide: Map of Meanings
- type: card-single
- title: A **Map of Meanings** — The Mental Picture
- subtitle: Imagine every sentence has a location

```mermaid
graph TB
    subgraph "Map of Meanings (2D simplification)"
      ML["🤖 Machine learning"]
      DL["🧠 Deep learning"]
      NN["⚙️ Neural networks"]
      KIM["🥬 How to make kimchi"]
      SOUP["🍲 Korean soup recipes"]
      BUS["🚌 Bus schedule"]
    end

    ML -.->|close| DL
    DL -.->|close| NN
    ML -.->|close| NN
    KIM -.->|close| SOUP
    KIM -.->|far| ML
    BUS -.->|far| everything

    style ML fill:#cce5ff
    style DL fill:#cce5ff
    style NN fill:#cce5ff
    style KIM fill:#d4edda
    style SOUP fill:#d4edda
    style BUS fill:#fff3cd
```

- card(yellow, 💡): The Intuition
  - Real embeddings live in 1000+ dimensional space, not 2D — but the idea is the same
  - "Find similar meaning" = "find points near each other on this map"
  - **You don't have to understand the dimensions — just trust the distance**

=====

## Slide: What is a Vector DB
- type: cards
- title: What is a **Vector Database**?

- card(blue, 🗄️): The Definition
  - A storage system designed to find **nearest neighbors** in vector space
  - Input: a query vector
  - Output: the top N stored vectors closest to it, with similarity scores

- card(green, 📚): What It Stores
  - For each piece of text: `(text, embedding_vector, optional_metadata)`
  - Example: `("Transformers use attention...", [0.12, -0.85, ...], {"source": "paper1.pdf"})`
  - You can store millions of these and search in milliseconds

- card(orange, 🛠️): Common Choices
  - **In-memory (numpy)**: simplest, good for thousands of chunks
  - **FAISS, Chroma**: open source, fast, easy to start
  - **Pinecone, Weaviate**: hosted, production-scale
  - For today: pure numpy — you'll see exactly what's happening, no magic

=====

## Slide: Similarity Search
- type: cards
- title: **Similarity Search** — Cosine Similarity in One Slide

- card(blue, 📐): The Math (One Formula)
  - Cosine similarity = `dot(a, b) / (norm(a) * norm(b))`
  - Output is between -1 and 1
  - **1.0 = identical direction**, 0 = unrelated, -1 = opposite
  - Most text embeddings stay in 0.0–1.0 range

- card(green, 🎯): How We Use It
  - Embed user's question → query vector `q`
  - For each chunk in store: compute `cosine_sim(q, chunk_vector)`
  - Sort by similarity (highest first)
  - Return top N

- card(orange, ⚡): Interpreting the Score
  - 0.85+ → very strong match (probably what user wants)
  - 0.65–0.85 → relevant, worth showing
  - Below 0.5 → weak — probably not useful
  - Threshold values depend on your embedding model

=====

## Slide: The RAG Pattern
- type: card-single
- title: The **RAG Pattern** — Retrieval-Augmented Generation
- subtitle: Search before you generate

```mermaid
graph LR
    Q[❓ User Question] --> E1[Embed Question]
    E1 --> S[Search Vector DB]
    S --> T[Top N Chunks<br/>+ similarity scores]
    T --> P[Build Prompt:<br/>Question + Chunks]
    P --> L[🤖 LLM Generates Answer]
    L --> A[💬 Answer with Citations]

    style Q fill:#fff3cd
    style S fill:#cce5ff
    style T fill:#d6e4f0
    style L fill:#ffe5cc
    style A fill:#d4edda
```

- card(yellow, 💡): Why "Augmented"?
  - The LLM's prompt is **augmented** with retrieved context
  - It answers based on what was just retrieved, not just training data
  - This is how ChatGPT handles file uploads, Notion AI, Perplexity, etc.

=====

## Slide: Memory of Past Tasks
- type: cards
- title: **Memory of Past Tasks** — Beyond Documents
- subtitle: The bigger picture for agentic AI

- card(blue, 📓): What to Remember
  - Past user questions + the agent's answers
  - Past tool calls + their results
  - Past failures + what fixed them
  - Reflexion critiques from Week 11

- card(green, 🔍): How Memory Helps
  - When a similar task comes up → retrieve past examples
  - "Last time I asked about X, the agent used tool Y and got result Z"
  - Avoids repeating same exploration; reuses lessons learned

- card(orange, ⚠️): Selective Memory Matters
  - Remember what worked → reinforce good patterns
  - Remember what failed → avoid same mistakes
  - But also: when should the agent **forget** outdated info?
  - This is the Week 12 discussion topic

=====

## Slide: When RAG Helps and Hurts
- type: cards
- title: When RAG **Helps** vs **Hurts**

- card(green, ✅): RAG Helps Most When
  - The answer lives in YOUR documents, not the LLM's training data
  - Documents are too many to paste in full
  - Users ask questions that map to specific passages
  - You need citations to actual sources

- card(red, ❌): RAG Hurts When
  - The retrieved chunks are not actually relevant (poor chunking, weak embeddings)
  - The question requires synthesizing across MANY chunks (top-N isn't enough)
  - The LLM gets confused by irrelevant retrieved context
  - Latency budget is tight (embedding + search adds overhead)

- card(orange, 🎯): Practical Tips
  - **Chunk size matters**: too small = lose context, too big = too much noise
  - **Always show similarity scores** to the user — transparency catches bad retrieval
  - **Hybrid search** (keyword + vector) often beats pure vector for technical domains

=====

## Slide: Lecture Summary
- type: cards
- title: Lecture Summary — **Memory and RAG**

- card(blue, 🔢): Embeddings
  - Turn text into number lists where similar meaning = similar numbers
  - This makes "find related text" a math problem (cosine similarity)

- card(green, 🗄️): Vector Database + Search
  - Stores `(text, embedding)` pairs
  - Given a query embedding, returns nearest neighbors with scores
  - You can build one in pure numpy for thousands of chunks

- card(orange, 🔁): The RAG Pattern
  - Embed query → search → retrieve top N → put in LLM prompt → generate
  - This is how AI assistants gain access to YOUR documents
  - For agentic AI: extends to remembering past tasks, failures, decisions

=====

# Part 2: Practice

## Slide: Practice
- type: title
- title: Part 2: **Practice**
- subtitle: Build a Paper Memory with Vector Search

=====

## Slide: Practice Overview
- type: cards
- title: Practice Overview — **What We'll Build**

- card(blue, 🎯): The Goal
  - Take the **sample papers in `docs/`** (3 Markdown papers are bundled)
  - Chunk them, embed each chunk, store in an in-memory vector DB
  - User asks a question → app shows **top N chunks** with similarity scores
  - Optional: pass top chunks to LLM for a synthesized answer

- card(green, 📁): Standalone Project — `practices/week12/`
  - `docs/` — 3 sample papers (add your own `.md` files, or upload in the app)
  - `memory.py` — chunking, embedding, vector store, search
  - `app.py` — a complete Streamlit app (no code from earlier weeks needed)

- card(orange, ⚡): Why Show Similarity Scores?
  - Transparency — user sees WHY this chunk was retrieved
  - If scores are all low (e.g., 0.3) → no good answer in the docs
  - Connects to Week 11: visible feedback enables judgment

=====

## Slide: Chunking
- type: practice
- title: Step 1 — **Chunking** (`memory.py`)
- subtitle: Split long Markdown files into searchable pieces

```python
# memory.py
import os                    # used by os.getenv in Step 2
from pathlib import Path

CHUNK_SIZE = 800       # characters per chunk
CHUNK_OVERLAP = 100    # overlap to preserve context across boundaries


def strip_frontmatter(text):
    """Remove YAML frontmatter (between --- markers) from a Markdown file."""
    if text.startswith("---"):
        parts = text.split("---", 2)
        if len(parts) >= 3:
            return parts[2].strip()
    return text


def chunk_text(text, size=CHUNK_SIZE, overlap=CHUNK_OVERLAP):
    """Split a long text into overlapping chunks."""
    chunks = []
    i = 0
    while i < len(text):
        chunks.append(text[i:i + size])
        i += size - overlap
    return chunks
```

- card(yellow, 💡): Why Strip Frontmatter?
  - The sample papers (like most converted PDFs) start with YAML metadata between `---` markers
  - If we don't strip it, **chunk 0 of every paper is metadata** — pollutes search
  - We chunk only the BODY for semantic search

- card(yellow, 💡): Why Overlap?
  - A sentence might be split across two chunks
  - Overlap ensures key phrases appear in at least one chunk fully
  - Typical: 10-15% overlap (here: 100/800 ≈ 12.5%)

=====

## Slide: Embedding
- type: practice
- title: Step 2 — **Embedding Function** (`memory.py`)
- subtitle: Convert text to a vector using Gemini embeddings

```python
import numpy as np

EMBEDDING_MODEL = os.getenv("EMBEDDING_MODEL", "gemini-embedding-001")
# Newer option: "gemini-embedding-2-preview" (multimodal: text, images, PDFs).
# Never mix models in one store — vectors from different models are not comparable.

def embed_text(client, text, model=EMBEDDING_MODEL):
    """Get an embedding vector for a single piece of text."""
    result = client.models.embed_content(model=model, contents=text)
    return np.array(result.embeddings[0].values)


def embed_batch(client, texts, model=EMBEDDING_MODEL):
    """Embed many texts in one API call (much faster + avoids rate limits)."""
    result = client.models.embed_content(model=model, contents=texts)
    return [np.array(e.values) for e in result.embeddings]
```

- card(yellow, 💡): Single vs Batch
  - `embed_text()` — for the user's QUERY (one text)
  - `embed_batch()` — for building the store (many texts in one call)
  - Batching is dramatically faster AND helps avoid 429 rate-limit errors

=====

## Slide: Playground
- type: practice
- title: Step 2½ — **Create `app.py` (v1): the Playground**
- subtitle: A runnable mini app: paste a paragraph → chunks → vectors

```python
# app.py (v1) — create the file now.  Run:  streamlit run app.py
import os
import streamlit as st
from dotenv import load_dotenv
from google import genai
from memory import chunk_text, embed_batch

load_dotenv()
client = genai.Client(api_key=os.environ.get("GOOGLE_API_KEY"))
model = os.environ.get("LLM_MODEL", "gemini-3.1-flash-lite")

st.title("🧠 Paper Memory (Vector Search)")

st.subheader("✂️ Try It First: Chunk & Embed a Paragraph")
demo_text = st.text_area("Paste a paragraph", height=120,
                         placeholder="Paste a few sentences from any paper or article…")
col1, col2 = st.columns(2)
demo_size = col1.slider("Chunk size (chars)", 50, 400, 150, step=10)
demo_overlap = col2.slider("Overlap (chars)", 0, 100, 30, step=10)

if st.button("✂️ Chunk & Embed", disabled=not demo_text.strip()):
    chunks = chunk_text(demo_text.strip(), size=demo_size, overlap=demo_overlap)
    st.write(f"→ **{len(chunks)} chunks** (size {demo_size}, overlap {demo_overlap})")
    with st.spinner("Embedding…"):
        vectors = embed_batch(client, chunks)
    for i, (ch, vec) in enumerate(zip(chunks, vectors)):
        with st.expander(f"chunk {i} — {len(ch)} chars → {len(vec)}-dim vector",
                         expanded=(i == 0)):
            st.markdown("**① Chunk text:**")
            st.text(ch)
            st.markdown(f"**② Embedding vector** (first 8 of {len(vec)} numbers):")
            st.code("[" + ", ".join(f"{v:+.4f}" for v in vec[:8]) + ", …]")
            st.markdown("**③ First 40 dimensions, visualized:**")
            st.bar_chart(vec[:40])

st.divider()
```

- card(yellow, 💡): Why a Playground?
  - The vector store is invisible — this makes the **text → chunk → vector** pipeline tangible on text YOU typed
  - Play with the sliders: small chunk size on a short paragraph shows the **overlap** clearly
  - Same `chunk_text` and `embed_batch` functions as the real pipeline — no demo-only code

=====

## Slide: Build the Store
- type: practice
- title: Step 3 — **Build the Vector Store** (`memory.py`)
- subtitle: Process all MD files into searchable chunks

```python
import time

DOCS_DIR = "docs"   # bundled sample papers; drop your own .md files here too

def build_vector_store(client, md_dir=DOCS_DIR,
                       batch_size=20, on_progress=None):
    """Read all MD files, chunk them, embed in batches.

    Args:
        on_progress: optional callback(fraction_done, status_text)
    """
    # 1) Collect all chunks first (strip YAML frontmatter from each file)
    chunks_meta = []
    for md_file in sorted(Path(md_dir).glob("*.md")):
        text = strip_frontmatter(md_file.read_text(encoding="utf-8"))
        for i, ch in enumerate(chunk_text(text)):
            chunks_meta.append({
                "text": ch, "source": md_file.name, "chunk_idx": i,
            })
    if not chunks_meta:
        raise FileNotFoundError(f"No .md files found in '{md_dir}/'")

    # 2) Embed in batches — much faster + dodges per-minute rate limits
    store = []
    total = len(chunks_meta)
    for start in range(0, total, batch_size):
        batch = chunks_meta[start:start + batch_size]
        try:
            vectors = embed_batch(client, [c["text"] for c in batch])
        except Exception as e:
            # Rate-limit hit? back off and retry once
            time.sleep(5)
            vectors = embed_batch(client, [c["text"] for c in batch])
        for c, v in zip(batch, vectors):
            store.append({**c, "embedding": v})
        if on_progress:
            on_progress((start + len(batch)) / total,
                        f"Embedded {start + len(batch)}/{total} chunks")
    return store
```

- card(yellow, 💡): Four Improvements over a Naive Loop
  - **Strip frontmatter** — chunk only body text, not YAML metadata
  - **Batch embedding** — typically 10-20x faster than per-chunk calls
  - **Progress callback + retry** — UI can show a progress bar, recovers from transient errors
  - **Fail loudly** — an empty `docs/` raises an error instead of silently building a 0-chunk store

=====

## Slide: Search Function
- type: practice
- title: Step 4 — **Similarity Search** (`memory.py`)
- subtitle: Cosine similarity, top-N results

```python
def cosine_sim(a, b):
    """Cosine similarity between two vectors."""
    return float(np.dot(a, b) / (np.linalg.norm(a) * np.linalg.norm(b)))


def search(client, query, store, top_k=5, query_vec=None):
    """Return top_k chunks most similar to query, sorted by similarity.

    Pass a precomputed query_vec to reuse it (e.g., for visualization).
    """
    if query_vec is None:
        query_vec = embed_text(client, query)
    scored = []
    for item in store:
        sim = cosine_sim(query_vec, item["embedding"])
        scored.append({**item, "similarity": sim})
    scored.sort(key=lambda x: -x["similarity"])
    return scored[:top_k]
```

- card(yellow, 💡): The Whole "Vector DB" in 6 Lines
  - This IS what a vector database does, just slower at scale
  - Real vector DBs use clever indexing (HNSW, IVF) for millions of vectors
  - For learning + thousands of chunks → numpy is perfect

=====

## Slide: Streamlit UI
- type: practice
- title: Step 5 — **Extend `app.py` (v2)**: Corpus, Build, Search
- subtitle: Build store once, query many times

```python
# app.py (v2) — extend the file you created in Step 2½.
# 1) Grow the imports at the top to:
from pathlib import Path
import pandas as pd
from memory import (DOCS_DIR, build_vector_store, search,
                    embed_text, embed_batch, chunk_text)

# 2) Append everything below AFTER the playground's st.divider()

# Corpus: bundled samples in docs/ + optional uploads
# Anchor to this file's folder — works no matter where streamlit is launched from
docs_dir = Path(__file__).parent / DOCS_DIR
docs_dir.mkdir(exist_ok=True)
uploaded = st.file_uploader("Add your own papers (.md / .txt)",
                            type=["md", "txt"], accept_multiple_files=True)
for f in uploaded or []:
    (docs_dir / f.name).write_bytes(f.getvalue())

md_files = sorted(docs_dir.glob("*.md"))
if md_files:
    st.write(f"📁 **{len(md_files)} documents**: " + ", ".join(f.name for f in md_files))
else:
    st.warning(f"`{DOCS_DIR}/` is empty — restore the samples or upload your own.")

if "vector_store" not in st.session_state:
    st.session_state.vector_store = None

if st.button("🔨 Build / Rebuild Vector Store", disabled=not md_files):
    bar = st.progress(0.0)
    status = st.empty()
    def cb(frac, msg):
        bar.progress(frac)
        status.text(msg)
    st.session_state.vector_store = build_vector_store(client, md_dir=docs_dir,
                                                       on_progress=cb)
    status.text(f"✅ Built store with {len(st.session_state.vector_store)} chunks")

# Results: samples of embedded chunks — see text → chunk → vector at a glance
if st.session_state.vector_store:
    st.subheader("🔬 Results: Samples of Embedded Chunks")
    st.caption("Original text → chunk (800 chars, 100 overlap) → embedding vector")
    for item in st.session_state.vector_store[:3]:
        vec = item["embedding"]
        with st.expander(
            f"{item['source']} — chunk {item['chunk_idx']} "
            f"({len(item['text'])} chars → {len(vec)}-dim vector)"
        ):
            st.markdown("**① Chunk text** (what got embedded):")
            st.text(item["text"][:400] + ("…" if len(item["text"]) > 400 else ""))
            st.markdown(f"**② Embedding vector** (first 8 of {len(vec)} numbers):")
            st.code("[" + ", ".join(f"{v:+.4f}" for v in vec[:8]) + ", …]")
            st.markdown("**③ First 40 dimensions, visualized:**")
            st.bar_chart(vec[:40])

query = st.text_input(
    "Ask about the papers",
    placeholder="e.g., How do CNNs classify weld flaws in ultrasonic testing?",
)
top_k = st.slider("How many results", 1, 10, 5)

if st.button("🔍 Search", disabled=not (query and st.session_state.vector_store)):
    with st.spinner("Searching..."):
        query_vec = embed_text(client, query)   # embed once, reuse for viz
        results = search(client, query, st.session_state.vector_store,
                         top_k=top_k, query_vec=query_vec)

    for i, r in enumerate(results, 1):
        with st.expander(
            f"#{i} — similarity {r['similarity']:.2%} — "
            f"{r['source']} (chunk {r['chunk_idx']})"
        ):
            st.write(r["text"])
            st.markdown(
                f"**Query vector vs chunk vector** (first 40 of {len(query_vec)} dims "
                "— the more the two lines move together, the higher the cosine similarity):"
            )
            st.line_chart(pd.DataFrame({
                "query": query_vec[:40],
                "chunk": r["embedding"][:40],
            }))
```

- card(yellow, 💡): Four Important Details
  - **Visible corpus** — the app lists exactly which files will be embedded; the Build button is disabled when `docs/` is empty (no silent empty store)
  - **Uploader** — students can add their own `.md`/`.txt` papers without touching the file system
  - **Progress callback** — wires `build_vector_store(on_progress=cb)` to `st.progress()` so the user sees embedding progress (not a frozen screen)
  - **Embedded-chunk samples** — after Build, the first 3 chunks are shown with their text and vector (first 8 numbers + a 40-dim bar chart); chunks 0–2 are adjacent, so you can SEE the 100-char overlap

=====

## Slide: Bonus — RAG Answer
- type: practice
- title: Step 6 (Bonus) — **Generate an Answer with Retrieved Context**
- subtitle: Full RAG — search results feed into LLM

```python
# Bonus: append to memory.py
def llm_call(client, model, prompt):
    """Minimal LLM wrapper (standalone — no dependency on earlier weeks)."""
    return client.models.generate_content(model=model, contents=prompt).text


def rag_answer(client, gen_model, query, store, top_k=5):
    """Retrieve top chunks, then ask LLM to answer with them as context."""
    results = search(client, query, store, top_k=top_k)
    context = "\n\n---\n\n".join(
        f"[Source: {r['source']}, similarity {r['similarity']:.2f}]\n{r['text']}"
        for r in results
    )
    prompt = f"""Answer the question using ONLY the context below.
If the context doesn't contain the answer, say so.

Context:
{context}

Question: {query}

Answer with citations to the source filenames."""
    return llm_call(client, gen_model, prompt), results
```

- card(yellow, 💡): Why a Tiny Wrapper?
  - One place to add retries, logging, or a model switch later
  - The whole practice stays self-contained — nothing imported from earlier weeks
  - Same pattern you used in Week 10's `evaluator.py`, redefined here on purpose

- card(yellow, 💡): Always Return BOTH
  - Return the answer AND the retrieved chunks
  - User can verify the answer against the actual sources
  - This is the practical version of "show your work"

=====

## Slide: Practice Checklist
- type: card-single
- title: ✅ **Week 12 Practice Checklist**

> Complete these stages in order:

### Stage 1 — Build the Memory
1. - [ ] Create `memory.py` with `strip_frontmatter()`, `chunk_text()`, `embed_text()`, `embed_batch()`
2. - [ ] Test `embed_text("hello")` — confirm you get a numpy array back
3. - [ ] Create `app.py` (v1) — the ✂️ playground: paste a paragraph → chunks → vectors
4. - [ ] Test `strip_frontmatter()` on a sample paper in `docs/` — does it remove the YAML block?
5. - [ ] Add `build_vector_store()` with `on_progress` callback support

### Stage 2 — Search
6. - [ ] Add `cosine_sim()` and `search()`
7. - [ ] Extend `app.py` to v2 (file list + uploader + `st.progress` callback wired)
8. - [ ] Build the store — watch the progress bar advance, then inspect the 🔬 embedded-chunk samples
9. - [ ] Ask a question from one of the sample papers — does the top result come from that paper?
10. - [ ] **Verify**: open the top chunk's text — is it body content (good) or YAML metadata (bug)?

### Stage 3 — Explore
11. - [ ] Ask a question NOT covered by any paper — what similarity scores do you see?
12. - [ ] Try chunk sizes 300, 800, 1500 — does retrieval quality change?
13. - [ ] Look at chunks that "felt wrong" — was the retrieval bad, or was the question ambiguous?

### Stage 4 — Bonus
14. - [ ] Add `llm_call()` + `rag_answer()` to `memory.py` and a "💬 RAG Answer" button in the app
15. - [ ] **Persistence**: save the store to a `.npz` file so you don't re-embed each session

=====

# Part 3: Discussion

## Slide: Discussion
- type: title
- title: Part 3: **Discussion**
- subtitle: Is Teaching AI a New Form of Mentorship?

=====

## Slide: Week 11 Discussion Recap
- type: cards
- title: Week 11 — **"Is Teaching AI a New Form of Mentorship?"**
- subtitle: 8 responses — the class says: wrong word, right loop

- card(green, 📊): The Vote
  - **Iron Man — automate the loop (1)**: Khine, Minh, Najwa
  - **Hulk — verify every fix (3)**: Jeonghyeon, Qasim
  - **Iron Man + Hulk (1,3)**: Seong su, Firman
  - **Defends the metaphor**: Rustam — "a new form of mentorship, but humans stay responsible"

- card(blue, 🤝): Where Everyone Converged
  - It's **not mentorship** — mentorship builds human judgment and character
  - Self-correction is an **optimization loop**: engineering, not a relationship
  - But the loop still needs a human at the checkpoints

- card(red, 🔥): Three Insights Worth Keeping
  - Name it correctly: quality control, not nurturing
  - A fix is verified against **external ground truth**, not the model's confidence
  - Guard the **critical** checkpoints — not every checkpoint

=====

## Slide: Three Takeaways
- type: cards
- title: Three Takeaways from **Your Responses**

- card(blue, 🏷️): Call It What It Is — Khine, Najwa, Firman
  - "Not mentorship, just quality control" — an optimization loop, functional engineering
  - Fail-safes, sandbox testing, auto-rollback: self-recovery is **standard systems engineering**, not nurturing
  - Mentorship belongs to humans; anthropomorphic words make the loop sound safer than it is

- card(orange, 🧪): Verify Against the World, Not the Model — Khine, Seong su
  - Every self-correction checked against **ground truth or physical measurement**, never the model's own confidence
  - AI can introduce **new errors while fixing old ones** (Jeonghyeon, Qasim)
  - Firman's refinement: humans verify **critical** checkpoints — total manual review doesn't scale

- card(purple, 🏗️): The Architect Writes the Protocols — Minh, Seong su
  - Our role: design the baseline protocols and **embed our feedback into them**
  - AI as a "supporting weapon" that strengthens human reasoning — not an independent pupil we raise
  - Rustam's dissent: keep the mentorship frame, as long as responsibility stays human

- highlight-quote: "Automate the fixing, keep the verification. Not mentorship, just quality control." — Khine

=====

## Slide: Connection to Today
- type: cards
- title: How This Connects to **Today's Practice**
- subtitle: Memory is NOT mentorship — but it changes what's possible

- card(blue, 🧠): What Memory Adds
  - Vector memory = the system "remembers" past documents and (optionally) past tasks
  - This isn't learning in the human sense — it's structured retrieval
  - Khine's point applies: it's indexed retrieval, not a relationship — don't anthropomorphize the loop

- card(green, 🏗️): The Architectural Question
  - You decide what goes INTO the memory (chunks, sources, metadata)
  - You decide what queries CAN be answered (the search interface)
  - You decide what should be FORGOTTEN (stale data, failed attempts)
  - This is exactly Minh's "chief architect" role — embed your judgment into the protocols

- card(orange, 🤔): The Selective Memory Problem
  - Should the agent remember its failed attempts?
  - If yes → it avoids repeating mistakes
  - If no → it stays unbiased, won't carry over wrong lessons
  - Today's discussion: **what should AI remember?** (this leads into next week)

=====

## Slide: Activity
- type: cards
- title: Activity — **Design the Memory Boundary**
- subtitle: 10 minutes — pair work

- card(blue, 📋): The Task
  - Imagine your midterm app, running for a year
  - Decide: what should it **remember**, what should it **forget**?
  - Make 3 lists: KEEP, FORGET, ASK USER

- card(orange, 💭): Categories to Consider
  - Past user questions + answers
  - Failed tool calls (what arguments crashed)
  - User corrections ("that's wrong, the answer is X")
  - Personal preferences ("I always want results in 2 paragraphs")
  - Old/outdated facts that have since changed

- card(green, ✅): The Test
  - Share with your partner — would their boundary settings match yours?
  - Where you disagree = where the architectural decision matters most

=====

## Slide: Discussion Questions
- type: card-single
- title: 🗣️ **Week 12 Discussion Questions** (UST LMS)

> Visit: **UST LMS → Class → Discussion**

1. Today you saw similarity scores for each retrieved chunk. **Did the scores match your intuition** of which papers were relevant? Share one example where the top score was the right answer, and one where it wasn't — what does that tell you about embedding limits?
2. Last week the class argued that calling AI self-correction "mentorship" makes the loop sound **safer than it is** (Khine: "not mentorship, just quality control"). After building a vector memory today, **does giving an AI "memory" carry similar risks of overclaiming**? When would you call this "remembering" vs just "indexed retrieval"?

=====

## Slide: Recommended Resources
- type: card-single
- title: Want to Learn More?

Vector Databases & Embeddings
> 📚 [Google: Embeddings Guide](https://ai.google.dev/gemini-api/docs/embeddings)
> 📚 [Pinecone Learning Center — Vector Embeddings 101](https://www.pinecone.io/learn/vector-embeddings/)
> 📚 [Chroma — Open-source Vector DB](https://docs.trychroma.com/)
&nbsp;

RAG Patterns
> 📚 [Anthropic: Contextual Retrieval](https://www.anthropic.com/news/contextual-retrieval)
> 📄 [Retrieval-Augmented Generation for NLP Tasks (Lewis et al., 2020)](https://arxiv.org/abs/2005.11401)
> 📄 [Lost in the Middle: How Language Models Use Long Contexts (2023)](https://arxiv.org/abs/2307.03172)
&nbsp;

Anthropic Free Online Courses
> 🎓 [Building with the Claude API](https://anthropic.skilljar.com/claude-with-the-anthropic-api)
> 🎓 [Introduction to Model Context Protocol](https://anthropic.skilljar.com/introduction-to-model-context-protocol)

=====

## Slide: Wrap-Up
- type: cards
- title: Wrap-Up of **Week 12**

- card(blue, 📖): Lecture
  - Embeddings turn text into number lists where similar meaning = similar numbers; vector DB = fast nearest-neighbor search over embeddings; RAG = retrieve before generate, with citations to actual sources

- card(green, 💻): Practice
  - Built a paper memory: chunk MD files → embed each chunk → store in numpy → search by cosine similarity; UI shows top N chunks with similarity scores for transparency

- card(orange, 🗣️): Discussion
  - Week 11 (8 responses): class rejects the "mentorship" metaphor — it's quality control, not nurturing; verify fixes against external ground truth at critical checkpoints; memory architecture = today's concrete example of that authorship

**Next week:** One agent becomes a team — **multi-agent systems**: roles, orchestration patterns, and who is allowed to see what.
