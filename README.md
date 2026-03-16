# SIH1706
Intelligent Enterprise Assistant: Enhancing Organizational Efficiency through AI-driven Chatbot Integration

## Hackathon: An Intelligent Enterprise Assistant for public sector (SIH 1706)

SWETHA A (212223220114)

### Problem Statement:
Description: Develop a chatbot using deep learning and natural language processing techniques to accurately understand and respond to queries from employees of a large public sector organization.

### 1. System Overview
The proposed system is an AI-powered enterprise assistant designed to support employees by providing instant responses to organizational queries and enabling intelligent document analysis.
The chatbot integrates Natural Language Processing (NLP), Retrieval-Augmented Generation (RAG), and scalable microservices architecture to ensure high accuracy, fast response time, and secure access.

### 2. High-Level Architecture

#### Frontend Layer
User interface for employee interaction.
#### Technologies:
React.js / Next.js (Web Interface)
Chat UI with file upload
Authentication page (2FA)
#### Functions:
Query input
Document upload
Response display
OTP verification
API Gateway / Backend Layer
Handles request routing and business logic.
#### Technologies:
FastAPI (Python) – high performance
REST API architecture
Async request handling
#### Responsibilities:
Authentication
Query processing
Document processing requests
Communication with AI services
AI / NLP Processing Layer
This is the core intelligence of the system.
Query Understanding
Use Transformer-based NLP models for intent detection.
#### Recommended models:
Sentence-BERT
MiniLM
DistilBERT
#### Process:
Convert query to embeddings
Match with knowledge base
Retrieve relevant response
Knowledge Retrieval (RAG Architecture)
Use Retrieval-Augmented Generation instead of rule-based chatbots.
#### Components:
Vector database
Embedding models
Retrieval engine
#### Workflow:
Convert documents to embeddings
Store in vector database
User query converted to embedding
Retrieve top relevant answers
### Tools:
FAISS
Pinecone
Weaviate

### 1. Text Extraction
PDF: PyPDF / pdfplumber
Scanned documents: Tesseract OCR
### 2. Summarization
Use Transformer summarization models
Example: T5 / BART
### 3. Keyword Extraction
TF-IDF
KeyBERT
### Output:
Security Module (2FA Authentication)
#### Authentication flow:
Employee enters email
Backend generates OTP
OTP sent via email service
User verifies OTP
Access granted
#### Technologies:
JWT authentication
Email OTP (SMTP / SendGrid)
Redis for OTP expiration
Database Layer
Two database systems for optimized performance.
Relational Database
For structured data.
### Example:
PostgreSQL
#### Stores:
User accounts
Authentication data
Chat logs
Vector Database
For semantic search.
#### Example:
FAISS
Pinecone
### Stores:
HR policy embeddings
IT support documents
Organization guidelines
### 3. Scalability Strategy
To support minimum 5 concurrent users with response time < 5 seconds:
Optimization techniques:
Asynchronous APIs
FastAPI async endpoints
Caching
Redis caching for frequent queries
Vector Search Optimization
FAISS indexing
Microservices Architecture
 Separate services for:
Authentication
NLP processing
Document analysis
Containerization
Docker deployment
### 4. System Workflow
#### Step 1: User Authentication
Employee logs in → email OTP verification → secure session created.
#### Step 2: Query Processing
User question → NLP module → embedding generation → vector search → retrieve answer → response returned.
#### Step 3: Document Upload
User uploads document → document parser → text extraction → summarization → keywords extracted → result returned.
### 5. Key Performance Goals

| Metric           | Target                    |
| ---------------- | ------------------------- |
| Response Time    | < 5 seconds               |
| Concurrent Users | ≥ 5                       |
| Query Accuracy   | ≥ 90%                     |
| Security         | Email 2FA                 |
| Scalability      | Microservice architecture |



### 6. Suggested Technology Stack

| Layer            | Technology               |
| ---------------- | ------------------------ |
| Frontend         | React / Next.js          |
| Backend          | FastAPI                  |
| AI Models        | HuggingFace Transformers |
| Embeddings       | Sentence-BERT            |
| Vector DB        | FAISS / Pinecone         |
| Document Parsing | PyPDF, Tesseract         |
| Summarization    | BART / T5                |
| Database         | PostgreSQL               |
| Caching          | Redis                    |
| Authentication   | JWT + Email OTP          |
| Deployment       | Docker + AWS             |



###  7. Key Innovation Points
The optimized system introduces:
Retrieval-Augmented AI chatbot
Semantic search for HR policies
AI-based document summarization
Vector database knowledge retrieval
Secure 2FA authentication
Scalable microservice architecture

   ✅ This approach ensures:
High accuracy responses
Fast processing (<5 sec)
Enterprise-level security
Scalability for future expansion
                                                                                                                                              
                                                                                                                             Swetha A(212223220114)
                          
