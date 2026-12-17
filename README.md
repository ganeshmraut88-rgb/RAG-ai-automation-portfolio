# AI & Automation Portfolio

[![Validate n8n workflows](https://github.com/ganeshmraut88-rgb/RAG-ai-automation-portfolio/actions/workflows/validate-n8n-workflows.yml/badge.svg)](https://github.com/ganeshmraut88-rgb/RAG-ai-automation-portfolio/actions/workflows/validate-n8n-workflows.yml)

[View the live portfolio prototype](https://ganeshmraut88-rgb.github.io/RAG-ai-automation-portfolio/rag-portfolio/)

Welcome to my hands-on portfolio showcasing projects in Generative AI, RAG, Agentic AI and workflow automation.

I am a Product Manager exploring practical AI solutions by combining product thinking, business problem-solving and technology.

## Product Overview

This portfolio demonstrates a document-based AI assistant: an ingestion workflow prepares documents and stores their embeddings in Supabase, then a chat agent retrieves relevant content to answer user questions. Together, the projects show an end-to-end RAG product concept built with n8n and Google Gemini.

## Project Brief

**Problem:** People need a practical way to find answers in their own documents without manually searching files or relying on an AI model's general knowledge.

**Objective:** Demonstrate an end-to-end Retrieval-Augmented Generation (RAG) solution that makes uploaded document content searchable and supports question answering grounded in that content.

**Proposed solution:** An n8n ingestion workflow retrieves documents from Google Drive, extracts and chunks their text, creates embeddings with Google Gemini, and stores them in Supabase. A connected chat agent retrieves relevant chunks and uses them to respond, with conversation memory for follow-up questions.

**Intended users:** Individuals or teams who need to ask questions about a private collection of documents.

**Success criteria:** Documents can be ingested into the vector store; relevant content can be retrieved for a question; and the agent responds using retrieved information or clearly says when the documents do not provide an answer.

**Scope:** This is a working portfolio prototype demonstrating the core workflow. Production deployment, access control, monitoring, and evaluation at scale are outside the current scope.

## Projects

### 01. RAG Ingestion Automation

**Technologies:** n8n | Google Gemini | Google Drive | Supabase

Built an automated pipeline to:
- Collect documents from Google Drive.
- Extract and process document content.
- Generate vector embeddings.
- Store searchable knowledge in Supabase.

[View Project →](Project-01-RAG-Ingestion/README.md)

**Prototype:** [View the n8n ingestion workflow](Project-01-RAG-Ingestion/rag-ingestion-workflow.json)

### 02. RAG Chat Agent

**Technologies:** n8n | Google Gemini | Supabase

Built an AI-powered assistant that:
- Understands natural-language questions.
- Retrieves relevant information from documents.
- Generates context-aware responses.
- Maintains conversational memory.

[View Project →](Project-02-RAG-Chat-Agent/README.md)

**Prototype:** [View the n8n chat agent workflow](Project-02-RAG-Chat-Agent/rag-chat-agent-workflow.json)

## Technology Stack

- **AI:** Google Gemini
- **Automation:** n8n
- **Vector Database:** Supabase
- **Document Storage:** Google Drive
- **Development:** VS Code, Git, GitHub

## About Me

I’m a Product Manager exploring how Generative AI, RAG, and automation can solve practical user and business problems. I focus on understanding needs, shaping them into clear product requirements, and translating ideas into useful solutions.

This portfolio reflects my hands-on learning—from outlining a product problem to building and documenting working AI workflow prototypes. I’m particularly interested in making AI experiences useful, grounded in relevant information, and designed around real user needs.

## Repository Purpose

This repository is a public portfolio of practical AI and automation work. It brings together project briefs, n8n workflow prototypes, a live portfolio website, and implementation evidence to show how a document-based RAG concept is designed and built. The workflows are learning prototypes and require your own service credentials to run.