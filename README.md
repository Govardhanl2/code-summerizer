# AI Document Summarizer

Full-stack MVP for uploading PDFs, DOCX, TXT, images, or a URL, then generating summaries, beginner explanations, keywords, tables, charts, recommendations, and document chat with Groq.

## Setup

1. Install dependencies:

```bash
npm install
```

2. Create `.env` from `.env.example` and add your Groq API key:

```bash
GROQ_API_KEY=your_key
GROQ_BASE_URL=https://api.groq.com/openai/v1
GROQ_MODEL=openai/gpt-oss-120b
YOUTUBE_API_KEY=optional_key
CHROMA_URL=http://localhost:8000
PORT=5000
```

3. Start ChromaDB separately:

```bash
pip install chromadb
chroma run --host localhost --port 8000
```

4. Run the app:

```bash
npm run dev
```

Frontend: `http://localhost:5173`
Backend: `http://localhost:5000`

## MVP Features

- Upload PDF, DOCX, TXT, and image files.
- Extract text from public URLs with Cheerio.
- Clean and chunk text before AI calls.
- Generate short summary, simple explanation, detailed summary, keywords, table rows, chart data, and an image prompt with Groq.
- Store chunks and metadata in ChromaDB when available.
- Chat with the processed document using retrieved context.
- Recommend Wikipedia and optional YouTube resources.
