# LocalAIAgentWithRAG

## Overview

**LocalAIAgentWithRAG** is a local, retrieval-augmented generation (RAG) AI agent designed to answer questions about a pizza restaurant by leveraging realistic restaurant reviews. The system combines local language models and vector databases for efficient, privacy-preserving, and contextually rich question-answering workflows.

## Features

- **Retrieval-Augmented Generation (RAG):** Fetches relevant reviews from a local dataset to ground answers in real-world feedback.
- **Local LLM Integration:** Uses `OllamaLLM` for fast, on-device inference.
- **Custom Prompting:** Tailored for restaurant-related queries, specifically pizza restaurants.
- **Embeddings and Vector Search:** Employs `langchain_ollama` and `langchain_chroma` for document embedding and similarity search.
- **Interactive CLI:** Users can interactively ask questions and receive answers in real-time.

## Project Structure

| File/Folder                       | Purpose                                                                                  |
|------------------------------------|-----------------------------------------------------------------------------------------|
| `main.py`                         | Entrypoint script. Loads the LLM, sets up the prompt, and drives the interactive Q&A loop.|
| `vector.py`                       | Handles embedding reviews, vector store setup, and document retrieval logic.            |
| `realistic_restaurant_reviews.csv` | Source data: realistic reviews for use in RAG.                                          |
| `requirements.txt`                | Python dependencies required to run the project.                                        |

## Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/Dewesh10/LocalAIAgentWithRAG.git
   cd LocalAIAgentWithRAG
   ```

2. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```
   Make sure you have a compatible Python environment (Python 3.8+ recommended).

## Usage

1. **Ensure Ollama and all dependencies are installed and configured.**
2. **Run the application:**
   ```bash
   python main.py
   ```
3. **Interact with the agent:**
   - You will be prompted to enter your question.
   - Type your question about the pizza restaurant and press Enter.
   - Type `q` to quit the application.

## How It Works

- On startup, the system checks if a vector database already exists. If not, it reads reviews from `realistic_restaurant_reviews.csv`, embeds them, and creates a local vector store.
- When a user asks a question, the agent retrieves the top relevant reviews and passes them, along with the question, to the language model.
- The LLM generates a response grounded in retrieved context.

## Dependencies

Key dependencies (see `requirements.txt` for details):
- `langchain`
- `langchain_ollama`
- `langchain_chroma`
- `pandas`
- `Ollama` and associated language models

## Example

```
-------------------------------
Ask your question (q to quit): What do customers say about the crust?
[Model returns a summary based on the most relevant reviews]
```

## Customization

- You can replace `realistic_restaurant_reviews.csv` with your own dataset to adapt the agent to different domains.
- Modify the prompt template in `main.py` for other types of questions or business verticals.

## License

[MIT License](LICENSE) – See the LICENSE file for details.

## Acknowledgments

- Built using the LangChain ecosystem and Ollama for local AI inference.

---

For issues or contributions, please open a pull request or raise an issue in the repository.# LocalAIAgentWithRAG
