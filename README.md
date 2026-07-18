# RAG System for Attentive 

**Author:** Elian Moreno

**Role:** Contributor (invited collaborator on private repository)

**Branch:** `rag-system`



## What is Attentive?

Attentive is an AI-powered classroom platform for professors, TAs, and students.
Professors upload lecture slides, run live sessions, generate quiz questions, and
track attendance. Students attend live sessions, answer questions in real time,
and use an AI tutor to ask questions about lecture content.

**Tech stack:** React, Node.js, Express, Supabase (PostgreSQL + Realtime +
Storage), Google Gemini API, Tailwind CSS, Vite.



## Problem

The AI tutor sent student questions directly to Gemini with no lecture context.
Gemini answered from general training knowledge, having no info on the lecture slides. The result was a generic answer when a student asked a question about specific lecture content or a professor's explanation.



## What I Built

A full RAG (Retrieval-Augmented Generation) pipeline that grounds the AI tutor
in the actual lecture content.

**Embedding pipeline (professor side):**
- Hooked into the existing PDF extraction flow
- After slide text is extracted and saved, each slide's content is sent to
  the embedding model and the resulting `vector(768)` is stored in a new
  `embedding` column on the `slides` table
- No new UI required since it fires automatically when a professor uploads a PDF

**Retrieval + prompt injection (student side):**
- When a student asks a question, the question text is embedded via
  `gemini-embedding-001`
- The resulting query vector is used to run a cosine similarity search against
  the stored slide embeddings
- The top 5 most relevant slides are retrieved and their text content is injected
  into the Gemini prompt alongside the student's question
- Falls back to the original generic prompt if embeddings are unavailable

**Database:**
- Enabled `pgvector` Postgres extension on Supabase
- Added `embedding vector(768)` column to `slides` table
- Created HNSW index on `slides.embedding` for fast cosine similarity search
- Wrote a `match_slides` Postgres RPC function scoped by `lecture_id`


## Implementation

`007_pgvector_embeddings.sql`  
- enables pgvector, adds embedding column, HNSW index, match_slides function 

`embeddings.js` 
- wraps gemini-embedding-001 API 

`lectures.js` 
- extended extract-text route to generate + store embeddings 

`ai.js` 
- extended chat route to retrieve relevant slides + inject into prompt 


## Design Doc

 [design_doc.md](./design_doc.md)


