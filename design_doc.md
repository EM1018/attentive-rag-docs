# Design Doc - RAG for Attentive


Project: Attentive RAG system 

Author: Elian Moreno
# 1. Problem
The Attentive learning platform utilizes AI to create an online interactive lecture space for students, professors, and TAs, by giving students the ability to use AI as a tutor, and allowing professors and TAs to auto-generate quiz questions from uploaded lecture content. Currently, when a student asks the AI tutor a question about lecture content, what’s sent is a generic prompt along with the student's question so the LLM has zero context. Introducing RAG grounds the LLM to specific lecture content. 
# 2. Requirements

- Users can use an AI-tutor that has context on their specific lecture content.
- Users can see the relevant history from their grounded lecture content.
- The system uses relevant slides to ground the LLM, allowing it to have context. 

- Chat history is saved (ai + student message)


# 3. Constraints/Assumptions
Cost constraint: LLM token usage

Throughput constraint: bounded by min(LLM request limit, Embedding model request limit)

Assumption: the professor has uploaded slides for this class. 

Assumption: the student is enrolled in the class and has access to lecture content. 

Assumption: the content of the slides primarily text

# 4. Request and Storage Estimations
Requests:
- Assume 10 weeks per quarter
per day assume ~30 to ~60 lecture slides (1 lecture slide per 1-2 minute of talking in a 65 minute lecture)
for lectures 3x a week this means there would be around 90-180 lecture slides per week (x10 = 900-1800 lecture slides)
 - Now for longer lectures (95 minutes)
there'd be about ~45 to ~90 lecture slides *again, 1 lecture slide per 1-2 minute of talking in a 95 minute lecture
for lectures 2x a week this would mean that there would be around 130-270 lecture slides per week (x10 = 1300-2700 lecture slides)
- Say 50-150 students per course
say during peak hours there's 75% of students using the AI tutor
that's ~35 students for a 50 student course and ~115 students for a 150 student course
say that there's about 25 requests/hr for each student at peak time 
that's ~875 requests/hr for smaller courses or ~2800 requests/hr for larger courses

- Now for storage estimation: 
Say that each slide chunk is 1 vector embedding. At one chunk per slide x ~1300 slides minimum then there’s 13000 chunks or a max of 27000 chunks
assuming we’re using the `google/text-embedding004` embedding model which has 768 embedding dimensions, then 768 x 4bytes per float = 3KB per chunk * 27000 = ~8MB of vector storage

# 5. Data Model
5.1 Entities & relationships
- The RAG system requires a new column to be added to the `slides` table, an `embedding` column since this is what allows the embedding search to occur
- The actual `slides.content` need to embedded into the LLM query after search 
- Each question, along with the response, is saved in the `ai_messages` table for each respective `role` (user/ai) and the corresponding `lecture_id`
* 1 lecture has n slides 
* 1 lecture has n ai_messages
* 1 user has n ai_messages

5.2 Access patterns 


Q1
- Store the embedding vector for each slide after the text is extracted from the PDF low <5s (non-critical, happens professor-side)

Q2

- Find the closest matching slides to the question asked by the student 
high  <1s since the student is waiting for an answer

Q3 

- Fetch the AI chat history for the student when entering tutor mode medium <1s per-session

Q4

- Insert the question and AI answer high  <1s every exchange

5.3 Indexes

Q1: no need for indexing as it only happens once

Q2: for this query, we’ll use an HNSW index on `slides.embedding` allowing for the similarity search to take place. The query can read something like so: 
`CREATE INDEX slides_embedding_hnsw ON slides 
 USING hnsw (embedding vector_cosine_ops);`

Q3/4: there already exists a lecture_id and user_id as foreign keys in the `ai_messages` table 


# 6. Architecture

![alt text](image.png)

- The professor uploads the pdf slides, then the text and path of the pdf files are written to the `lectures` table 
- Each slides text is sent to the embedding model API 
- The embeddings are written back to the `slides` table
- When a student sends a question, the question is sent the to embedding model API resulting in another vector embedding, but instead of being stored, it is used to search the `slides` table
- Most relevant slide content and the original question is embedded into the prompt 
- The student receives the answer from Gemini

