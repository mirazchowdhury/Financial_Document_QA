# Financial Document QA

A Gradio based question answering application for financial policy PDF documents. The application allows a user to upload a PDF, provide a Together AI API key, process the document, and ask natural language questions. It extracts text from the PDF, creates searchable chunks, stores them in a FAISS vector index, retrieves relevant document sections, and generates answers with page references.

## Repository Link

```text
https://github.com/mirazchowdhury/Financial_Document_QA
```

## Project Summary

This project is a document question answering system for financial policy documents. It is designed for users who need to read long finance related PDF files and quickly ask questions about budgets, revenue sources, fiscal plans, debt policy, emergency funds, tax policy, and economic targets.

The application uses a Retrieval Augmented Generation workflow. First, the PDF text is extracted page by page. Then the text is split into smaller chunks. Each chunk is converted into an embedding using a Hugging Face sentence transformer. The chunks are stored in a FAISS vector database. When a user asks a question, the system retrieves the most relevant chunks and sends them to a Together AI hosted Llama model through LangChain. The answer is then shown inside the Gradio chat interface with page references.

## Main Features

1. PDF upload through a Gradio web interface.
2. PDF text extraction with page number tracking.
3. FAISS based vector search for fast document retrieval.
4. Hugging Face sentence transformer embeddings.
5. Together AI Llama model integration.
6. LangChain conversational retrieval pipeline.
7. Conversation memory for follow up questions.
8. Answer generation with source page references.
9. Status messages during PDF processing.
10. Error handling for missing API key, missing PDF, unreadable PDF, and model response issues.
11. Shareable Gradio web interface.
12. Local browser based user experience.

## Current Repository Structure

```text
Financial_Document_QA/
    README.md
    app.py
    requirements.txt
```

## File Details

## app.py

This is the main application file. It contains the full document QA workflow.

Main responsibilities:

1. Imports Gradio, PyPDF2, Together AI, LangChain, FAISS, Hugging Face embeddings, memory, and helper modules.
2. Defines a custom LangChain compatible wrapper around the Together AI chat completion API.
3. Extracts text from uploaded PDF files using PyPDF2.
4. Stores page numbers inside LangChain document metadata.
5. Splits extracted text into smaller chunks with overlap.
6. Creates embeddings using `sentence-transformers/all-MiniLM-L6-v2`.
7. Builds a FAISS vector database from the document chunks.
8. Creates a conversational retrieval chain.
9. Builds a Gradio interface for API key input, PDF upload, PDF processing, and chat.
10. Adds page references to generated answers.
11. Launches the Gradio app on port `7860`.

## requirements.txt

The dependency file currently contains all packages on a single line.

Current content:

```text
gradio PyPDF2 together faiss-cpu langchain langchain-community langchain-huggingface sentence-transformers
```

A cleaner format is shown below.

```text
gradio
PyPDF2
together
faiss-cpu
langchain
langchain-community
langchain-huggingface
sentence-transformers
```

## Technology Stack

## Application Layer

1. Python.
2. Gradio.

## PDF Processing

1. PyPDF2.
2. LangChain Document object.

## Retrieval Layer

1. RecursiveCharacterTextSplitter.
2. Hugging Face embeddings.
3. FAISS vector database.

## LLM Layer

1. Together AI.
2. Meta Llama 3.3 70B Instruct Turbo.
3. Custom LangChain LLM wrapper.

## Memory Layer

1. ConversationBufferMemory.
2. ConversationalRetrievalChain.

## Full Workflow

```text
User uploads PDF
    PyPDF2 extracts text page by page
        LangChain Document objects are created
            Text is split into chunks
                Hugging Face embeddings are generated
                    FAISS vector database is created
                        User asks a question
                            Similar chunks are retrieved
                                Together AI Llama generates answer
                                    Gradio displays answer with page references
```

## Core Components

## TogetherLLM

`TogetherLLM` is a custom LangChain compatible class that wraps the Together AI chat completion API.

Main settings:

```text
model: meta-llama/Llama-3.3-70B-Instruct-Turbo
temperature: 0.3
max_tokens: 1000
```

The class receives a prompt from LangChain and sends it to Together AI. It returns the generated response text.

## PDF Text Extraction

The function `extract_text_from_pdf` reads the uploaded PDF and creates one LangChain `Document` object per page.

Each document contains:

```text
page_content: extracted page text
metadata:
    page: page number
    source: financial_policy
```

If a page has no readable text, the function stores a placeholder message for that page. This makes the processing status easier to understand.

## Vector Database Creation

The function `build_vector_db` creates a FAISS vector store.

Chunk settings:

```text
chunk_size: 1000
chunk_overlap: 100
```

Embedding model:

```text
sentence-transformers/all-MiniLM-L6-v2
```

The embedding model runs on CPU by default.

## Chatbot Creation

The function `create_chatbot` creates a LangChain conversational retrieval chain.

Retriever settings:

```text
search_type: similarity
retrieved_chunks: 4
```

The chain uses conversation memory so that follow up questions can refer to earlier questions and answers.

## Gradio Interface

The app interface contains:

1. Together API key field.
2. PDF upload field.
3. Process PDF button.
4. Status message box.
5. Chat window.
6. Question input box.
7. Ask button.
8. Sample question guide.

## Installation

Clone the repository.

```bash
git clone https://github.com/mirazchowdhury/Financial_Document_QA.git
cd Financial_Document_QA
```

Create a virtual environment.

```bash
python -m venv .venv
```

Activate the virtual environment on Windows.

```bash
.venv\Scripts\activate
```

Activate the virtual environment on Linux or macOS.

```bash
source .venv/bin/activate
```

Upgrade pip.

```bash
python -m pip install --upgrade pip
```

Install dependencies.

```bash
pip install -r requirements.txt
```

If package installation fails because the dependency file is written on one line, rewrite `requirements.txt` using the clean format shown earlier.

## Together AI Setup

The application requires a Together AI API key.

Steps:

1. Create a Together AI account.
2. Open the API key section.
3. Create or copy an API key.
4. Start this application.
5. Paste the API key into the Gradio password field.

Security reminder:

Do not commit your Together AI API key to GitHub. Do not share it in screenshots, logs, or public notebooks.

## How to Run

Run the application from the repository root.

```bash
python app.py
```

The app starts on:

```text
http://127.0.0.1:7860
```

The current code also uses Gradio share mode. This may generate a temporary public Gradio link.

## How to Use

1. Run the application.
2. Open the local Gradio URL in your browser.
3. Paste your Together AI API key.
4. Upload a financial policy PDF.
5. Click the process PDF button.
6. Wait until the status says that the PDF was processed.
7. Type a question about the document.
8. Click Ask or press Enter.
9. Read the generated answer and page reference.

## Example Questions

## Budget Questions

1. What is the total budget allocation?
2. How much is allocated for infrastructure spending?
3. What are the main revenue sources?
4. Which sectors receive the highest funding?

## Policy Questions

1. What is the debt policy outlined in the document?
2. What are the main financial objectives?
3. How is fiscal responsibility maintained?
4. What does the policy say about emergency funds?

## Economic Planning Questions

1. What are the economic growth targets?
2. Are there any tax policy changes mentioned?
3. What are the key risks discussed in the document?
4. What are the planned investment areas?

## Example Output

```text
Question:
What are the main revenue sources?

Answer:
The document identifies tax revenue, grants, service charges, and other government receipts as major revenue sources.

Reference:
Page 12
```

The exact output depends on the uploaded document content.

## Supported Document Type

The current application supports:

```text
PDF files
```

The PDF should contain selectable text. Scanned image only PDFs may not produce useful text with PyPDF2.

## Important Code Formatting Note

The current `app.py` source appears compressed into very long lines in the repository viewer. Python usually needs proper line breaks and indentation. If the file does not run after cloning, reformat the file into normal Python style before starting the app.

## Limitations

1. The app works best with text based PDF documents.
2. Scanned PDF files may return no extractable text.
3. The application depends on a valid Together AI API key.
4. Internet connection is required for Together AI responses.
5. The embedding model may download during the first run.
6. Conversation memory exists only during the running session.
7. Uploaded documents are processed in memory and not stored as a persistent knowledge base.
8. There is no authentication beyond the API key input.
9. There is no database.
10. There is no user management.
11. There is no Dockerfile in the current repository.
12. The app does not currently support OCR for scanned documents.
13. The current dependency file should be reformatted for easier installation.
14. The repository does not show a license file.

## Common Errors and Fixes

## No module named package

Cause:

A required package is missing.

Fix:

Install all dependencies again.

```bash
pip install -r requirements.txt
```

Or install packages one by one:

```bash
pip install gradio
pip install PyPDF2
pip install together
pip install faiss-cpu
pip install langchain
pip install langchain-community
pip install langchain-huggingface
pip install sentence-transformers
```

## Please upload a PDF file

Cause:

The process button was clicked without selecting a PDF.

Fix:

Upload a valid PDF file first.

## Please enter your Together API key

Cause:

The API key field is empty.

Fix:

Paste your Together AI API key into the API key field.

## No readable text found in the PDF

Cause:

The PDF may be scanned, image based, encrypted, or poorly formatted.

Fix:

Use a selectable text PDF, or add OCR support with Tesseract, EasyOCR, or a cloud OCR service.

## Failed to build search database

Cause:

Embedding creation or FAISS indexing failed.

Fix:

Check package versions, available RAM, and whether the embedding model downloaded correctly.

## Failed to create chatbot

Cause:

The Together API key may be invalid, expired, or out of credits.

Fix:

Check the API key and Together AI account status.

## Slow PDF Processing

Possible causes:

1. PDF is large.
2. Many pages are present.
3. Embedding model is loading for the first time.
4. CPU resources are limited.

Possible fixes:

1. Test with a smaller PDF.
2. Use fewer pages.
3. Increase available RAM.
4. Run on a stronger machine.

## Security Notes

1. Never commit API keys to GitHub.
2. Do not upload confidential financial documents to a public hosted interface.
3. Be careful when using Gradio share links because a share link can make the app reachable outside your local machine.
4. Avoid logging private document content.
5. Add authentication before using this app in a team or public environment.
6. Review Together AI data handling rules before sending sensitive documents.
7. Keep uploaded documents on trusted machines only.

## Suggested Improvements

1. Reformat `app.py` into standard readable Python.
2. Convert hardcoded settings into a configuration file.
3. Add `.env` based API key loading as an option.
4. Add OCR support for scanned PDFs.
5. Add support for multiple uploaded PDFs.
6. Add persistent vector store saving and loading.
7. Add document deletion and reset options.
8. Add better answer grounding checks.
9. Add confidence or retrieved context preview.
10. Add chat export.
11. Add Docker support.
12. Add unit tests for PDF extraction and vector database creation.
13. Add a production deployment guide.
14. Add a license file.
15. Add a smaller local LLM option for offline use.
16. Add citations with chunk text previews.
17. Add file size limits for uploaded PDFs.
18. Add a clear privacy policy section for financial documents.

## Suggested `.gitignore`

```text
.venv/
__pycache__/
*.pyc
.env
uploads/
outputs/
vector_store/
*.log
.ipynb_checkpoints/
.idea/
```

## Suggested Future Project Structure

```text
Financial_Document_QA/
    app/
        ui/
            gradio_app.py
        services/
            pdf_service.py
            vector_service.py
            qa_service.py
        core/
            config.py
        schemas/
            document_schema.py

    tests/
        test_pdf_service.py
        test_vector_service.py

    app.py
    requirements.txt
    .env.example
    README.md
```

## Production Notes

For production use:

1. Disable public share links unless needed.
2. Use environment variables for secrets.
3. Add login protection.
4. Limit file size.
5. Add OCR only if scanned documents are required.
6. Add document cleanup after session end.
7. Use private hosting for sensitive financial files.
8. Monitor API cost and token usage.
9. Add logs without storing private document text.
10. Add clear user guidance for safe document upload.

## License

No license file was visible in the repository when this README was prepared. Add a license before public reuse or deployment.

## Author

Miraz Uddin Chowdhury

Repository:

```text
https://github.com/mirazchowdhury/Financial_Document_QA
```
