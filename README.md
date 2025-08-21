# 📊 Financial Policy Document Chatbot

A powerful AI-powered chatbot that can read, understand, and answer questions about financial policy documents. Upload a PDF document and get instant answers with page references.

## 🚀 Features

- **PDF Document Processing**: Extract and analyze text from financial policy PDFs
- **Intelligent Q&A**: Ask questions in natural language and get accurate answers
- **Source References**: Every answer includes page number references from the original document
- **Conversation Memory**: The chatbot remembers context from previous questions
- **Vector Search**: Uses FAISS for efficient similarity search through document content
- **User-friendly Interface**: Clean web interface built with Gradio

## 🛠️ Installation

### Prerequisites

- Python 3.8 or higher
- Together AI API key (free signup at [together.ai](https://together.ai))

### Step 1: Clone or Download the Code

Save the provided Python code as `app.py` in your project directory.

### Step 2: Install Required Packages

```bash
pip install gradio PyPDF2 together langchain langchain-community langchain-huggingface faiss-cpu sentence-transformers
```

### Alternative Installation (if you encounter issues):

```bash
# Install packages one by one
pip install gradio
pip install PyPDF2
pip install together
pip install langchain
pip install langchain-community
pip install langchain-huggingface
pip install faiss-cpu
pip install sentence-transformers
```

### For GPU Support (Optional - for faster processing):

```bash
pip install faiss-gpu  # instead of faiss-cpu
```

## 🔑 Getting Your Together AI API Key

1. Visit [together.ai](https://together.ai)
2. Sign up for a free account
3. Navigate to your API settings/dashboard
4. Copy your API key
5. Keep it secure - you'll need it to run the chatbot

## 🚀 Running the Application

### Method 1: Local Development

```bash
python app.py
```

### Method 2: Specify Port (if default port is busy)

```bash
python app.py
```

Then modify the launch parameters in the code if needed.

The application will start and show you a local URL (usually `http://127.0.0.1:7860`) and a public URL for sharing.

## 📖 How to Use

### Step 1: Start the Application

Run the Python script and open the provided URL in your browser.

### Step 2: Enter API Key

- Paste your Together AI API key in the "Together API Key" field
- This is required for the AI to generate responses

### Step 3: Upload PDF Document

- Click "Choose File" and select your financial policy PDF
- Supported format: PDF files only
- The document should contain readable text (not just images)

### Step 4: Process the Document

- Click "📄 Process PDF" button
- Wait for the status to show "✅ Successfully processed PDF..."
- This may take 30-60 seconds depending on document size

### Step 5: Ask Questions

- Type your question in the text box
- Click "🔍 Ask" or press Enter
- View the response with page references

## 💡 Sample Questions

Here are some example questions you can ask:

**Budget & Finance:**

- "What is the total budget allocation?"
- "How much is allocated for infrastructure spending?"
- "What are the main revenue sources?"

**Policy Details:**

- "What is the debt management strategy?"
- "What are the key financial objectives?"
- "How is fiscal responsibility maintained?"

**Specific Information:**

- "What does the policy say about emergency funds?"
- "Are there any tax policy changes mentioned?"
- "What are the economic growth targets?"

## 🔧 Troubleshooting

### Common Issues and Solutions

**1. "No module named 'xyz'" Error**

```bash
# Install the missing package
pip install [package-name]
```

**2. "No extractable text found" Message**

- Ensure your PDF contains selectable text (not just images)
- Try a different PDF or convert image-based PDFs to text-based ones

**3. API Key Issues**

- Verify your Together AI API key is correct
- Check if you have remaining API credits
- Ensure you're connected to the internet

**4. "Error creating chatbot" Message**

- Check your API key is valid
- Ensure all packages are installed correctly
- Try restarting the application

**5. Slow Processing**

- Large PDFs take more time to process
- Consider using GPU version of FAISS for faster processing
- Ensure stable internet connection

### Performance Tips

**For Better Accuracy:**

- Use high-quality, text-based PDFs
- Ensure document text is well-formatted
- Ask specific questions rather than very broad ones

**For Faster Processing:**

- Keep PDF size reasonable (under 50 pages for optimal performance)
- Close other applications to free up memory
- Use a stable internet connection

## 📁 Project Structure

```
financial-policy-chatbot/
│
├── app.py                 # Main application file
├── README.md             # This file
└── requirements.txt      # Package dependencies (optional)
```

### Optional: Create requirements.txt

```txt
gradio
PyPDF2
together
langchain
langchain-community
langchain-huggingface
faiss-cpu
sentence-transformers
```

Then install with:

```bash
pip install -r requirements.txt
```

## 🔒 Security Notes

- Never share your Together AI API key publicly
- The application processes files locally and doesn't store your documents
- API calls are made directly to Together AI's secure servers

## 🤝 Support

If you encounter issues:

1. **Check the Status Messages**: The app provides detailed status updates
2. **Review Error Messages**: Look at the console output for detailed error information
3. **Verify Prerequisites**: Ensure all packages are installed and API key is valid
4. **Test with Simple PDF**: Try with a small, text-based PDF first

## 📝 Technical Details

**Technologies Used:**

- **Frontend**: Gradio (Python web interface)
- **PDF Processing**: PyPDF2
- **AI Model**: Meta Llama 3.3 70B via Together AI
- **Vector Database**: FAISS
- **Embeddings**: HuggingFace Sentence Transformers
- **Framework**: LangChain

**System Requirements:**

- RAM: 4GB minimum, 8GB recommended
- Storage: 2GB free space for models and processing
- Internet: Required for AI API calls

## 🎯 Features in Detail

### Document Processing

- Extracts text from each page of the PDF
- Splits content into manageable chunks for better search
- Creates embeddings for semantic search
- Maintains page references for citations

### Intelligent Search

- Uses vector similarity search to find relevant content
- Combines multiple relevant sections for comprehensive answers
- Provides context-aware responses

### Conversation Memory

- Remembers previous questions and answers
- Allows follow-up questions without losing context
- Maintains conversation flow naturally

---

**Happy chatting with your financial policy documents! 🎉**
