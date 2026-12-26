# NoteMind RAG Assistant

NoteMind is a study assistant that answers questions about your course notes. It uses retrieval-augmented generation (RAG): it finds the most relevant parts of the notes, then asks a language model to answer from those parts only.

The models run locally through [Ollama](https://ollama.com), so no API key is needed. The whole project is one notebook, [NoteMind_RAG_Assistant.ipynb](NoteMind_RAG_Assistant.ipynb).

## How it works

1. **Load** the notes from `document/network_security.txt`.
2. **Split** the text by chapter, then into chunks of up to 800 characters with a 150-character overlap.
3. **Embed** each chunk with `nomic-embed-text`.
4. **Store** the embeddings in an in-memory Chroma collection that uses cosine distance.
5. **Retrieve** the 3 closest chunks. If the question names a chapter ("chapter 3"), only that chapter is searched.
6. **Answer** with the `phi` model, which is told to use only the retrieved text and to say so when the answer isn't there.

Each answer is printed with its source chapters and their similarity scores.

## Setup

You need Python 3.13 (the version used for development) and Ollama installed and running.

```bash
git clone https://github.com/hassan-dev241/notemind-rag-assistant.git
cd notemind-rag-assistant
python -m venv .venv
```

Activate the environment:

```bash
.venv\Scripts\activate         # Windows
source .venv/bin/activate      # macOS / Linux
```

Install the packages and download both models:

```bash
pip install -r requirements.txt
ollama pull nomic-embed-text
ollama pull phi
```

## Usage

Open the notebook in VS Code (with the Jupyter extension), select the `.venv` kernel, and run all cells from top to bottom. To use JupyterLab instead, install it first with `pip install jupyterlab`.

To ask your own question, add a cell at the end:

```python
ask("Why is Telnet unsafe?")
```

### Example output

```text
Question: What is the difference between IDS and IPS?
Answer: An IDS watches traffic and raises an alert, while an IPS can also block the traffic.
Sources: ['chapter 4 (0.615)', 'chapter 2 (0.59)', 'chapter 1 (0.583)']
```

For a question outside the notes, such as "Who won the World Cup?", the assistant declines to answer.

## Using your own notes

Put a UTF-8 `.txt` file in `document/` and change `file_path` in the notebook. Each chapter must start on a new line with `Chapter <number>`, for example `Chapter 1: Network Basics`. Text before the first chapter heading is ignored.

Restart the kernel before you run the notebook with a different file, so chunks from the old notes don't stay in the collection.

## Settings

| Setting | Where | Default |
| --- | --- | --- |
| Chunk size and overlap | `RecursiveCharacterTextSplitter(...)` | 800 / 150 |
| Chunks retrieved | `k` in `retrieve()` | 3 |
| Embedding model | `OllamaEmbeddings(...)` | `nomic-embed-text` |
| Chat model | `ChatOllama(...)` | `phi:latest`, temperature 0 |

## Limitations

- Only plain text files are supported; PDFs are not loaded yet.
- The vector store is not saved to disk, so it is rebuilt each time the kernel restarts.
- Each question is answered on its own, with no chat history.
- `phi` is a small model and can add details that are not in the notes, so check important answers against the source chapters.

## Project structure

```text
.
├── NoteMind_RAG_Assistant.ipynb   # the full RAG pipeline
├── document/
│   └── network_security.txt       # sample course notes
├── requirements.txt               # pinned dependencies
├── LICENSE
└── README.md
```

## License

Released under the [MIT License](LICENSE).
