# Project 01 – RAG Ingestion Automation

## Project Overview
An automated document ingestion pipeline built using n8n, Google Gemini and Supabase. The workflow converts documents into searchable knowledge that can be used by an AI-powered assistant.

## Problem Statement
AI assistants cannot automatically access private or custom business documents. A reliable process is needed to collect, process and store document information for accurate AI-powered responses.

## Solution
Built an automated workflow that:
- Fetches documents from Google Drive.
- Extracts text from PDF files.
- Splits documents into smaller overlapping chunks.
- Generates vector embeddings using Google Gemini.
- Stores document chunks and embeddings in Supabase.

## Technology Stack
- n8n – Workflow automation
- Google Drive – Document storage
- Google Gemini – Embedding generation
- Supabase – Vector database

## Workflow
Google Drive → Download Document → Extract Text → Chunking → Gemini Embeddings → Supabase

## Execution Status
Successfully executed the ingestion automation.

## Key Learnings
- Understanding document ingestion in RAG.
- Working with vector embeddings.
- Connecting AI models with automation workflows.
- Storing and retrieving document knowledge.

## Project Assets
- [n8n workflow JSON](rag-ingestion-workflow.json)
- [Ingestion workflow screenshot](../../assets/screenshots/rag-ingestion-workflow.png)
- [Supabase output screenshot](../../assets/screenshots/supabase-output.png)

## Screenshots

### 1. RAG Ingestion Workflow
![RAG Workflow](../../assets/screenshots/rag-ingestion-workflow.png)

### 2. Supabase Output
![Supabase Output](../../assets/screenshots/supabase-output.png)