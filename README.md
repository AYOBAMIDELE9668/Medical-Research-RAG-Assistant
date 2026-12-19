# Medical-Research-RAG-Assistant
An AI-powered research assistant that uses Retrieval-Augmented Generation (RAG) to search, analyse, summarise, and compare medical research papers.
# The system combines semantic search with Google's Gemini model to generate answers grounded in information retrieved from uploaded research documents.

The project was developed in Python using Google Colab. It demonstrates how Large Language Models (LLMs), vector embeddings, semantic retrieval, and document processing work together to support medical literature research.

## 1. Project Overview

Medical research produces large volumes of scientific publications. Reviewing multiple papers manually takes time, especially when researchers need to identify findings, compare methodologies, understand limitations, and locate supporting evidence.

The Medical Research RAG Assistant addresses this challenge by providing an interactive system for querying a collection of medical research papers.

Users upload PDF research papers, and the system extracts their contents, divides the text into smaller chunks, generates embeddings, and retrieves relevant passages when users ask questions.

Google Gemini then uses the retrieved passages to generate evidence-grounded responses.

The assistant is designed for medical literature exploration and research support. It does not diagnose medical conditions or recommend treatments.

## 2. Project Objectives

The main objectives are to:

- Build a Retrieval-Augmented Generation system for medical research.
- Extract and process information from medical research PDFs.
- Generate semantic embeddings from research documents.
- Implement similarity-based document retrieval.
- Integrate Gemini for evidence-grounded question answering.
- Summarise individual research papers.
- Compare findings across multiple research papers.
- Extract research methodologies, findings, and limitations.
- Maintain source filenames and page references.
- Evaluate retrieval performance using similarity scores.
- Develop an interactive research assistant in Google Colab.

## 3. Key Features

### PDF Document Ingestion

The system accepts multiple PDF research papers through the Google Colab upload interface.

It extracts text from individual pages and retains the original filenames and page numbers.

### Research Metadata Extraction

The system extracts available PDF metadata, including:

- Document title.
- Author.
- Subject.
- Page count.
- File size.

Metadata availability depends on the information embedded in each PDF.

### Text Cleaning and Preprocessing

Extracted text undergoes preprocessing to remove unnecessary whitespace, null characters, and formatting inconsistencies.

This improves the consistency of the text before chunking and embedding generation.

### Intelligent Text Chunking

The system divides research documents into smaller text segments.

Each chunk contains:

- Unique chunk identifier.
- Source filename.
- Original page number.
- Extracted text.

The implementation uses a configurable chunk size of 900 characters with an overlap of 150 characters.

### Semantic Embedding Generation

The system uses the Sentence Transformers model:

`sentence-transformers/all-MiniLM-L6-v2`

The model converts research text into numerical vector representations.

These embeddings allow the system to identify passages with similar semantic meaning, even when the wording differs.

### Semantic Search and Retrieval

The system uses cosine similarity to retrieve research passages relevant to a user's question.

NumPy and Scikit-learn handle the similarity calculations.

The system ranks retrieved passages according to their similarity scores.

### AI-Powered Research Question Answering

Google Gemini 2.5 Flash generates answers using the retrieved research evidence.

The assistant is instructed to:

- Use the supplied research evidence.
- Avoid inventing research findings.
- Distinguish findings from hypotheses.
- Identify conflicting research results.
- Explain evidence limitations.
- Include source filenames and page numbers.
- State when the available documents do not answer a question.

### Research Paper Summarisation

Users can request summaries of individual research papers.

The summarisation function extracts information about:

- Research objectives.
- Background.
- Methodology.
- Data sources.
- Main findings.
- Results.
- Research limitations.
- Conclusions.
- Future research directions.

### Cross-Paper Research Comparison

The assistant retrieves relevant passages from the research collection and compares them.

It examines:

- Research objectives.
- Methodologies.
- Research approaches.
- Main findings.
- Similarities.
- Differences.
- Conflicting findings.
- Research limitations.
- Research gaps.

### Research Methodology Extraction

The system extracts methodological information from individual papers, including:

- Research design.
- Research approach.
- Data collection methods.
- Dataset information.
- Sample size, where reported.
- Models and algorithms.
- Evaluation metrics.
- Experimental procedures.
- Methodological limitations.

### Research Findings and Limitations Extraction

The system identifies reported findings, results, strengths, limitations, research gaps, and recommendations for future research.

It instructs Gemini to distinguish reported results from interpretation.

### Citation and Source Validation

The system performs basic source validation.

It checks whether:

- The referenced filename exists in the uploaded collection.
- The referenced page number falls within the document's page range.

This validates source and page existence. It does not independently establish whether a citation supports the associated claim.

### Research Evaluation

The project includes basic retrieval and answer-generation evaluation.

It measures average cosine similarity across retrieved passages for a collection of test questions.

It also checks whether Gemini returns a non-empty answer.

### Interactive Research Interface

The project uses IPyWidgets to provide an interactive question-answering interface inside Google Colab.

Users enter research questions and receive generated responses based on retrieved research evidence.

## 4. System Architecture

The system follows a Retrieval-Augmented Generation architecture.

```text
             MEDICAL RESEARCH PDFS
                       |
                       v
              PDF DOCUMENT UPLOAD
                       |
                       v
                TEXT EXTRACTION
                       |
                       v
                TEXT CLEANING
                       |
                       v
               TEXT CHUNKING
                       |
                       v
             SENTENCE TRANSFORMERS
                       |
                       v
              EMBEDDING GENERATION
                       |
                       v
              NUMPY VECTOR STORAGE
                       |
                       |
             USER RESEARCH QUESTION
                       |
                       v
              QUERY EMBEDDING
                       |
                       v
              COSINE SIMILARITY
                       |
                       v
              SEMANTIC RETRIEVAL
                       |
                       v
              RELEVANT TEXT PASSAGES
                       |
                       v
               GEMINI 2.5 FLASH
                       |
                       v
              GENERATED RESPONSE
                       |
                       v
              RESEARCH ASSISTANT
```

## 5. Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Google Colab | Development environment |
| Google Gemini 2.5 Flash | AI-powered response generation |
| Google Gen AI SDK | Gemini API integration |
| Sentence Transformers | Text embedding generation |
| all-MiniLM-L6-v2 | Embedding model |
| NumPy | Vector operations and embedding storage |
| Scikit-learn | Cosine similarity calculations |
| PyMuPDF | PDF text extraction |
| Pandas | Research metadata and evaluation tables |
| IPyWidgets | Interactive Colab interface |
| JSON | Processed document storage |

## 6. Project Implementation

The project was implemented through the following development stages.

| Stage | Implementation |
|---|---|
| 1 | Gemini API configuration |
| 2 | Research PDF uploads |
| 3 | PDF text extraction |
| 4 | Metadata extraction |
| 5 | Text cleaning |
| 6 | Medical research chunking |
| 7 | Embedding model loading |
| 8 | Embedding generation |
| 9 | Semantic retrieval |
| 10 | RAG question answering |
| 11 | Research paper summarisation |
| 12 | Cross-paper comparison |
| 13 | Methodology extraction |
| 14 | Findings and limitations extraction |
| 15 | Source validation |
| 16 | Retrieval and answer evaluation |
| 17 | Interactive research interface |
| 18 | Data export |

## 7. Installation and Setup

### Requirements

- Python 3.10 or later.
- Google Colab account.
- Gemini API key.
- Medical research papers in PDF format.
- Internet connection.

### Step 1: Clone the Repository

```bash
git clone https://github.com/AYOBAMIDELE9668/Medical-Research-RAG-Assistant.git
```

```bash
cd Medical-Research-RAG-Assistant
```

Replace the repository URL if you use a different GitHub repository name.

### Step 2: Install Dependencies

Run the following command in Google Colab:

```python
%pip install -q \
    google-genai \
    sentence-transformers \
    pymupdf \
    numpy \
    pandas \
    scikit-learn \
    ipywidgets
```

The project uses NumPy-based similarity search instead of ChromaDB.

It does not require Google ADK or manual OpenTelemetry upgrades.

### Step 3: Configure Gemini API

```python
from getpass import getpass
from google import genai

GEMINI_API_KEY = getpass("Enter your Gemini API key: ")

client = genai.Client(
    api_key=GEMINI_API_KEY
)

GEMINI_MODEL = "gemini-2.5-flash"
```

### Step 4: Upload Research Papers

Upload your medical research PDFs through the Google Colab file upload interface.

The system processes the uploaded documents and retains their source filenames.

### Step 5: Run the Notebook

Execute the notebook cells sequentially, starting with Gemini configuration and continuing through document processing, retrieval, generation, evaluation, and the interactive interface.

## 8. Example Research Questions

The assistant supports questions about the contents of the uploaded research collection.

Example questions:

**Question 1**

How does Retrieval-Augmented Generation improve the accuracy and reliability of medical question-answering systems compared with using large language models alone?

**Question 2**

What are the major challenges and limitations of implementing RAG in healthcare, particularly regarding medical knowledge retrieval, hallucinations, data privacy, and evidence reliability?

Other possible questions include:

- What are the main applications of RAG in healthcare?
- What research methodologies do the selected papers employ?
- What limitations do researchers identify in medical RAG systems?
- How do the selected papers differ in their approaches to retrieval?
- What future research opportunities do the papers identify?

The quality of each response depends on the content and coverage of the uploaded documents.

## 9. Evaluation Strategy

The project implements basic evaluation procedures.

### Retrieval Evaluation

The system tests a collection of research questions and calculates the average cosine similarity of the retrieved passages.

This provides an indication of semantic similarity between the questions and retrieved text.

### Answer Generation Evaluation

The system checks whether Gemini generates a non-empty response for each evaluation question.

### Citation Validation

The system checks whether referenced source files exist and whether page numbers fall within the documents' page ranges.

### Evaluation Limitations

These checks do not establish factual correctness, clinical validity, retrieval precision, or citation entailment.

A more comprehensive evaluation would require human-reviewed relevance labels, answer-groundedness assessment, citation support verification, and a larger evaluation dataset.

## 10. Project Outputs

The notebook exports the processed research data in the following formats:

| File | Description |
|---|---|
| `medical_research_chunks.json` | Extracted and processed research chunks |
| `medical_research_embeddings.npy` | Generated numerical embeddings |
| `medical_research_metadata.csv` | Research document metadata |

These files support reuse of the processed data without repeating the entire extraction and embedding process.

The original research PDFs should also be retained because the exported chunks and embeddings do not replace the source documents.

## 11. Current Implementation Status

| Feature | Status |
|---|---|
| Gemini API integration | Implemented |
| PDF ingestion | Implemented |
| Text extraction | Implemented |
| Metadata extraction | Implemented |
| Text preprocessing | Implemented |
| Chunking | Implemented |
| Embedding generation | Implemented |
| Semantic retrieval | Implemented |
| RAG question answering | Implemented |
| Paper summarisation | Implemented |
| Cross-paper comparison | Implemented |
| Methodology extraction | Implemented |
| Findings extraction | Implemented |
| Basic source validation | Implemented |
| Retrieval evaluation | Implemented |
| Answer-generation checks | Implemented |
| Interactive Colab interface | Implemented |
| Data export | Implemented |

## 12. Limitations

The current implementation has several limitations.

1. The system only searches documents uploaded by the user. It does not automatically retrieve newly published medical research.

2. Character-based chunking does not fully preserve scientific document structure, such as tables, equations, figures, and section boundaries.

3. The embedding model is a general-purpose model rather than a specialised biomedical embedding model.

4. Cosine similarity retrieval does not include hybrid search, reranking, or query expansion.

5. Long research papers are truncated during some analysis operations because the implementation limits the amount of text sent to Gemini.

6. Generated summaries and comparisons require verification against the original papers.

7. Basic citation validation checks filenames and page numbers but does not verify whether cited passages support individual claims.

8. Average cosine similarity is not sufficient to establish retrieval quality.

9. The system does not independently verify the scientific validity or clinical reliability of published research.

10. The system does not provide medical diagnoses or treatment recommendations.

## 13. Future Improvements

Potential improvements include:

- Integration of biomedical embedding models such as PubMedBERT.
- Hybrid retrieval combining semantic and keyword search.
- Cross-encoder reranking.
- Structure-aware chunking for scientific publications.
- Better extraction of tables, figures, and references.
- Automated retrieval from PubMed and Europe PMC.
- Research paper classification.
- Research quality assessment.
- More advanced citation verification.
- RAGAS-based evaluation.
- Human-reviewed retrieval benchmarks.
- Streamlit web interface.
- Persistent vector database integration.
- Multi-agent research analysis.
- Research knowledge graph construction.
- Exportable research reports.

These are proposed improvements and are not part of the current implementation.

## 14. Responsible AI Considerations

Medical research requires careful handling of evidence.

This project is intended for educational and research purposes.

The assistant should not be treated as a substitute for qualified medical professionals.

Important considerations include:

- Verify generated responses against original research papers.
- Check publication dates and research context.
- Distinguish preliminary findings from established evidence.
- Avoid treating correlations as proof of causation.
- Review conflicting research findings.
- Protect confidential and identifiable information.
- Do not use generated responses as individual medical instructions.

## 15. Skills Demonstrated

This project demonstrates practical experience in:

- Python programming.
- Artificial intelligence.
- Machine learning.
- Natural Language Processing.
- Large Language Models.
- Retrieval-Augmented Generation.
- Semantic search.
- Vector embeddings.
- Document intelligence.
- PDF processing.
- Prompt engineering.
- Gemini API integration.
- Information retrieval.
- AI system evaluation.
- Research automation.

## 16. Author

**Anyasi Ayobamidele Peace**

Data Scientist | AI Engineer | Machine Learning Engineer

GitHub: [AYOBAMIDELE9668](https://github.com/AYOBAMIDELE9668)

## 17. License

This project is intended for educational and research purposes.

A formal open-source licence should be added to the repository before others reuse, modify, or distribute the code.

---

## Conclusion

The Medical Research RAG Assistant demonstrates how document processing, semantic retrieval, vector embeddings, and Large Language Models work together to support medical literature analysis.

The project provides a foundation for building more advanced AI-powered research systems capable of processing scientific publications and generating evidence-grounded insights.
