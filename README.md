# Root-Cause Analysis & Aspect-Based Feedback Mining for Dental Devices (NLP)

[![Python](https://img.shields.io/badge/Python-3.10+-blue.svg)](https://www.python.org/)
[![HuggingFace](https://img.shields.io/badge/NLP-Transformers%20%7C%20BERTopic-yellow.svg)]()
[![Domain](https://img.shields.io/badge/Domain-Post_Market_Surveillance-purple.svg)]()

## Overview
Field service reports, technical support tickets, and clinician reviews contain high-value engineering insights locked inside unstructured text. Manually auditing thousands of reports delays root-cause identification for R&D and Quality Assurance teams.

This repository implements an end-to-end **NLP and Post-Market Surveillance** pipeline to automatically cluster failure modes, extract affected hardware/software components, and track emerging reliability issues over time.

## Key Engineering & Mathematical Highlights
- **Dynamic Topic Modeling:** Uses **BERTopic** (sentence embeddings + UMAP + HDBSCAN) to discover latent failure clusters and track their frequency evolution across product generations.
- **Domain-Specific NER:** Extracts structured entities—device subsystem (e.g., handpiece, sensor, firmware), failure symptom, and corrective action—from noisy technician notes.
- **Aspect-Based Sentiment Analysis (ABSA):** Separates clinician feedback into actionable dimensions (ergonomics, UI/software, reliability, image quality).
- **RAG-Powered Diagnostic Assistant:** Indexes historical service logs in a vector database (`FAISS`/`Chroma`) to help field technicians retrieve past root causes and fixes.

## Dataset
- **Primary Dataset:** [FDA MAUDE Database](https://www.accessdata.fda.gov/scripts/cdrh/cfdocs/cfmaude/search.cfm) filtered specifically for dental medical devices (radiology systems, dental units, sterilizers, handpieces).

## Evaluation Metrics
- **Topic Quality:** Coherence Score ($C_v$) and Topic Diversity.
- **Extraction Accuracy:** Token-level Precision, Recall, and **Macro F1-Score** on manually annotated validation subsets.
- **Retrieval Quality:** Recall@K and Mean Reciprocal Rank (**MRR**) for the technician troubleshooting assistant.

## Repository Structure
```text
├── ingestion/          # FDA MAUDE dental device parser and text cleaner
├── topic_modeling/     # BERTopic pipeline and temporal trend tracking
├── extraction/         # Component & failure-mode NER and ABSA modules
├── rag/                # Vector indexing and technician troubleshooting retriever
└── dashboard/          # Interactive report for R&D and QA failure trends
Roadmap
[ ] Build FDA MAUDE ingestion pipeline filtered by dental device product codes

[ ] Train BERTopic model and generate failure-mode trend visualizations

[ ] Implement component/symptom extraction and software-vs-hardware classifier

[ ] Build lightweight RAG prototype for technician troubleshooting queries

[ ] Export structured QA summary tables for root-cause reporting
