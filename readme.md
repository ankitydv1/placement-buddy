#PLACEMET BUDDY

#OVERVIEW
-Placement Buddy is an AI-powered resume evaluation and placement assistance web application designed to help candidates analyze their resumes and improve their    job readiness. The system processes resumes, extracts structured data, evaluates skills, and provides AI-driven feedback along with job match percentage.

#FEATURES
-Resume upload and processing (PDF support)
-Automated text extraction from resumes
-Structured parsing of candidate information
-Skill extraction using NLP techniques
-Matching skills with job descriptions
-AI-powered resume analysis and feedback
-Job match percentage calculation
-Secure user authentication system
-Tech Stack
-Python
-FastAPI
-MongoDB
-GPT-4o (OpenAI API)
-spaCy
-pdfplumber
-Regex
-JWT Authentication
-System Architecture

#The application follows an end-to-end pipeline:
-Resume Upload
-PDF Text Extraction using pdfplumber
-Data Preprocessing and Cleaning
-Structured Information Parsing
-Skill Extraction using spaCy and Regex
-Database Storage in MongoDB
-Job Role Matching Logic
-GPT-4o-based Resume Analysis
-Generation of Feedback and Match Score
-API Response Delivery
-Key Functionalities
-Resume Processing
-Handles uploaded resumes and extracts raw text from PDF files for further analysis.

#Skill Extraction Engine
-Uses NLP techniques (spaCy) and pattern matching (Regex) to identify technical and soft skills from resumes.
-AI-Based Analysis
-Integrates GPT-4o to generate intelligent feedback on resume quality, structure, and improvement areas.
-Job Matching System
-Compares extracted skills with job descriptions to calculate a match percentage.
-Authentication System

#Implements JWT-based authentication for secure user login and session management.

