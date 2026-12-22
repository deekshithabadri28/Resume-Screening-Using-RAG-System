# Resume Screening Using RAG System

## Project Overview
An AI-powered Resume Screening System built using Retrieval-Augmented Generation (RAG). It retrieves relevant information from candidate resumes and generates answers to user queries based on the retrieved content.

## Problem Statement
Manually reviewing multiple resumes can be time-consuming. This project aims to simplify resume screening by enabling users to ask questions and retrieve relevant candidate information through an AI-powered system.

## Key Features
- Resume-based information retrieval.
- Natural language question answering.
- Context-aware responses.
- Candidate information extraction from retrieved resume content.
- Answers grounded in retrieved information.
- Avoids generating unsupported candidate details.

## Technologies Used
- Python
- Jupyter Notebook
- Retrieval-Augmented Generation (RAG)
- OpenAI API

## Project Files
- Resume_Screening_Using_RAG_System_Project.ipynb – Main project implementation.
- Resume RAG.txt – System prompt.
- ground truths.txt – Reference answers used for evaluation.
- questions.txt – Sample questions used to test the system.

## How It Works
1. Resume documents are processed.
2. Relevant resume information is retrieved based on user queries.
3. Retrieved content is passed to the AI model.
4. The system generates answers using the retrieved information.

## Note
- Replace the empty OPENAI_API_KEY value in the notebook with your own OpenAI API key before running the cells.
- The original resume dataset is not included to protect candidate privacy.
