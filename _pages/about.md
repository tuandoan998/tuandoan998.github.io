---
permalink: /
title: "About me"
author_profile: false
---

## Freelance AI/ML Engineer: Computer Vision, OCR & RAG

I am a freelance AI/ML engineer with 5+ years of experience designing, building, and deploying deep learning, computer vision, and LLM-powered systems. Since February 2026 I have been working independently with clients on image retrieval and document extraction problems, bringing the production experience I gained at logistics and media companies.

I focus on the hard parts that generic tools miss: messy scanned documents, edge cases on unseen data, and retrieval quality that holds up in production.

## Freelance Work

**Freelance AI/ML Developer** | Independent Projects (Feb 2026 - Present)

**⌚ Watch Identification (Image Retrieval System)**
- Architected and deployed an end-to-end image retrieval system for accurate watch identification
- Trained a metric learning model to produce discriminative embeddings, then retrieved visually similar watches from a reference gallery via exact cosine similarity search

**🏦 Financial Document OCR Extraction**
- Developed robust models to extract MICR (Magnetic Ink Character Recognition) numbers from bank checks
- Extracted key-value financial data from French tax documents
- Ran rigorous accuracy audits and edge-case testing to ensure reliability on unseen data

## What I Can Build for You

### 🔍 Image Retrieval & Computer Vision
Visual search and identification systems: give it one image, get a ranked list of matches back.

- Metric learning pipelines (DeiT, TripletMargin loss) with L2-normalized embeddings and cosine similarity search, FAISS-indexable for large galleries
- Custom object detection and segmentation (YOLO v5-v11, DeepLabV3, U2-Net) with TFLite conversion for mobile
- Real-time detection and tracking (YOLOv5, ByteTrack)

**Tech Stack:** PyTorch, timm, Vision Transformers (DeiT), FAISS, YOLO, OpenCV, TFLite

### 📄 OCR & Intelligent Document Processing
I turn messy, scanned, and rotated documents into clean, validated structured data: bank checks, tax forms, invoices, shipping documents.

- Text detection and recognition fine-tuned on your character set (PaddleOCR, MMOCR, Tesseract)
- Deskew, denoise, and contrast preprocessing for low-quality scans
- Key-value extraction with LLM structured output and Pydantic validation
- Low-confidence fields routed to human review instead of failing silently

**Tech Stack:** PaddleOCR, MMOCR, Tesseract, DocTR, PyMuPDF, pdfplumber, Docling, OpenCV, GPT-4, Pydantic

### 🧠 LLM & RAG Systems
RAG systems that actually work in production, with a focus on the retrieval side: parsing, chunking, indexing, and ranking.

- Document ingestion for PDF, DOCX, XLSX, and PPTX
- Hybrid retrieval (BM25 + dense embeddings) with cross-encoder re-ranking
- Quantitative evaluation with RAGAs and DeepEval (faithfulness, relevancy, context precision)

**Tech Stack:** LangChain, LlamaIndex, HuggingFace, GPT-4, Gemini, Llama 3, Chroma, FAISS

### ⚙️ Deployment & MLOps
FastAPI, Docker, Azure ML, MLflow, Airflow, and CI/CD-oriented ML pipelines.

See case studies in my [portfolio](/portfolio/).

## Previous Experience

**Machine Learning Engineer** | CyberLogitec (Sep 2021 - Feb 2026)
- Built LLM & RAG systems: HR-Chatbot, Codebase-Chatbot, Terminal-Chatbot, and Document Q&A
- Designed a multi-tenant indexing and retrieval system with duplicate prevention, custom chunking, and hybrid retrieval + reranking
- Improved container number recognition accuracy from 91% to 98.1% (more data, newer models, better post-processing, ensembling)
- Built document intelligence pipelines to classify shipping documents and extract key-value pairs
- Integrated speech-to-text, text-to-speech, and OCR into a robotic system

**Computer Vision Engineer** | VCCorp (Nov 2020 - Sep 2021)
- Trained an adult content detection model for large-scale video moderation, outperforming the legacy model in precision and recall

**Education**
- Bachelor of Computer Science, University of Science – VNU-HCMC (2016-2020), Honors Program, GPA 8.19/10
- Thesis: Vietnamese Handwritten Text Recognition using Transformer models (10/10)

## Publications
"Transformer-Based Model for Vietnamese Handwritten Word Image Recognition" - 2020 7th NAFOSTED Conference on Information and Computer Science (Best Paper Award, 2nd author). [Paper](https://ieeexplore.ieee.org/document/9335877)

## Let's Work Together

I'm available for freelance projects. If you need to identify products from images, pull reliable data out of scanned documents, or build a RAG system your users can trust, send me a short description of the problem and some sample data.

[💼 LinkedIn](https://linkedin.com/in/tuan-doan-cv/) | [💻 GitHub](https://github.com/tuandoan998)
