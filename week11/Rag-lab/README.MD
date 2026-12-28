# Course Material RAG Lab

A beginner-friendly Python project with five RAG (retrieval augmented generation) experiments.

## Folder structure

```text
course_rag_lab/
├── main.py
├── requirements.txt
├── README.md
├── data/              (your .txt course files)
│   ├── rag_basics.txt
│   ├── information_retrieval.txt
│   └── transformers.txt
└── chroma_db/         (created automatically)
```

## Run in VS Code

1. Install Python 3.10 or newer, VS Code and the Python extension.
2. Open the project folder: **File > Open Folder**.
3. Open a terminal: **Terminal > New Terminal**.
4. Create and activate a virtual environment.

   Windows:
   ```bash
   python -m venv venv
   venv\Scripts\activate
   ```

   macOS/Linux:
   ```bash
   python3 -m venv venv
   source venv/bin/activate
   ```

5. Install the packages and run:
   ```bash
   pip install -r requirements.txt
   python main.py
   ```

The embedding model is downloaded on the first run, so you need internet.

## Experiments

| Option | What it does |
|---|---|
| 1 | Compares Sentence Transformers, TF-IDF and BM25 |
| 2 | Cleans, chunks and stores documents in MongoDB |
| 3 | Measures Chroma HNSW recall and latency |
| 4 | Compares chunk sizes and k using Hit Rate@K and MRR |
| 5 | Starts the RAG API with citations |
| 0 | Exits |

## MongoDB (option 2)

Install and start MongoDB Community Server. The default address is `mongodb://localhost:27017/`. To use another address, set the `MONGO_URI` environment variable.

## Test the API (option 5)

Open `http://127.0.0.1:8000/docs`, select **POST /ask**, click **Try it out** and enter:

```json
{
  "question": "What is retrieval augmented generation?",
  "k": 3
}
```

Press `Ctrl+C` in the terminal to stop the server.

## Ollama (optional)

Install and start Ollama, then run:

```bash
ollama pull llama3.2
```

Without Ollama, the API returns the retrieved course text instead of a generated answer.

## Your own course material

Add `.txt` files to `data/`. Then edit `EVALUATION_SET` in `main.py` with your own questions and the filename that answers each one.

## Notes

- The sample dataset is small and meant for learning.
- HNSW recall may be 1.0 on small data.
- Hit Rate@K and MRR are only meaningful if the evaluation labels are correct.
- The API rebuilds embeddings for every question. For larger projects, load a saved index instead.
