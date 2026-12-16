# Project 02 – RAG Chat Agent

## Project Overview
An AI-powered conversational assistant built using n8n, Google Gemini and Supabase. It answers user questions using information retrieved from uploaded documents.

## Problem Statement
Traditional AI models may generate incorrect answers when they do not have access to specific business documents or private knowledge.

## Solution
Developed a Retrieval-Augmented Generation (RAG) chat agent that:
- Accepts questions through a chat interface.
- Uses Google Gemini to understand user queries.
- Retrieves relevant information from Supabase.
- Generates answers grounded in retrieved documents.
- Maintains conversation context using memory.

## Technology Stack
- n8n – Workflow automation and AI agent orchestration
- Google Gemini – AI language model and embeddings
- Supabase – Vector database
- Window Buffer Memory – Conversation context

## Workflow Architecture
User Query → RAG Agent → Supabase Retrieval → Relevant Document Chunks → AI Response

## Key Features
- Document-based question answering
- Semantic search and retrieval
- Context-aware conversations
- Source-grounded responses
- Fallback when relevant information is unavailable

## Execution Status
Hands-on workflow implementation and testing.

## Key Learnings
- Building AI agents with n8n.
- Connecting vector databases with AI agents.
- Implementing retrieval-based question answering.
- Managing conversational memory.

## Project Assets
- [n8n workflow JSON](rag-chat-agent-workflow.json)
- [Chat workflow screenshot](../../assets/screenshots/rag-chat-workflow.png)
- [Successful chat execution](../../assets/screenshots/rag-chat-agent-success.png)

## Execution Evidence

### RAG Chat Agent – Successful Execution

The AI agent successfully retrieved relevant information from the resume stored in the Supabase vector database and generated a contextual response.

![RAG Chat Agent Execution](../../assets/screenshots/rag-chat-agent-success.png)

**Result:** Successful document retrieval and AI-generated response.