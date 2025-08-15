# ClinFuse-Desktop
A cross-platform desktop app that fuses structured labs/meds with unstructured notes. Ask clinical questions and get cited passages from notes plus simple, auditable rule-based alerts on labs and medications.

## Stack

 - Desktop: Tauri, Svelte
 - NLP: Python, sentence-transformers Clinical/Bio, FAISS
 - Structured API: .NET 8 minimal API, SQLite
 - Data: synthetic FHIR or handcrafted JSON

## How it works

- ETL loads synthetic patients into SQLite
- Notes are chunked and embedded with ClinicalBERT, indexed in FAISS
- Tauri app calls FastAPI for retrieval answers and .NET API for rule alerts
