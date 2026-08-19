# AI-Powered Resume Screening & Job Matching System

An LLM-powered system that analyzes job descriptions and resumes,
extracts structured information, evaluates candidate-job alignment,
and ranks candidates based on their overall match.

## Features

- Extracts structured requirements from job descriptions
- Parses resumes from PDF and DOCX files
- Extracts candidate skills, education, experience, projects, and certifications
- Compares candidate profiles with job requirements
- Identifies matching and missing skills
- Evaluates experience requirements
- Generates an overall candidate match score
- Provides an AI-generated recruitment verdict
- Processes and ranks multiple resumes

## Tech Stack

- Python
- Groq LLM API
- Pydantic
- PyPDF
- python-docx
- python-dotenv

## How It Works

Job Description
        ↓
LLM-based Job Requirement Extraction
        ↓
Structured Job Data

Resume PDF/DOCX
        ↓
Text Extraction
        ↓
LLM-based Resume Parsing
        ↓
Structured Candidate Data

Job Data + Candidate Data
        ↓
LLM-based Matching
        ↓
Match Score + Matching Skills + Missing Skills + Verdict
        ↓
Candidate Ranking

## Project Structure

```text
.
├── resume_parser.py
├── job_description.txt
├── requirements.txt
├── .gitignore
├── README.md
└── resumes/