# System Design – StudySpark AI

## Overview

StudySpark AI is an interactive learning assistant that processes uploaded PDFs and provides summaries, explanations, Q&A, and quizzes to enhance student learning.

## Architecture

Frontend:
- Streamlit web interface for user interaction

Backend:
- Python application layer

AI Layer:
- Gemini or OpenAI API for text understanding and generation

Document Processing:
- PyPDF for extracting text from uploaded PDFs

## System Flow

1. User uploads PDF document
2. Document processor extracts text
3. Content sent to AI model
4. AI generates summary and key points
5. User asks questions or requests quiz
6. AI responds interactively
7. Quiz generated and feedback provided

## Components

### UI Module
Handles user uploads, displays summaries, chat responses, and quizzes.

### PDF Processor
Extracts readable text from uploaded documents.

### AI Prompt Handler
Sends processed text and user queries to AI model.

### Quiz Generator
Creates quizzes from document content.

## Deployment (Proposed)

- Hosted on AWS EC2 / Streamlit Cloud
- Uses cloud-based AI APIs
- GitHub for version control

## Future Enhancements

- Learning progress tracking
- Weak topic detection
- Local language support
- Voice interaction

## Impact

StudySpark AI enables faster understanding, active learning, and improved retention by transforming passive study material into interactive experiences.
