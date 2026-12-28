# Experiment 10: Comparison of BERT, DistilGPT-2 and Flan-T5 Using FastAPI

## 1. Project Description
This project compares three Transformer-based language models: **BERT, DistilGPT-2, and Flan-T5** using a single FastAPI web application.

The application allows users to enter a question or sentence and compare how the three models generate or predict answers. It also measures the response time of each model and evaluates their performance using a predefined set of questions.

## 2. Technologies Used
- Python 3.10–3.12
- FastAPI
- Hugging Face Transformers
- PyTorch
- BERT (bert-base-uncased)
- DistilGPT-2
- Flan-T5-small
- HTML, CSS and JavaScript
- Uvicorn

## 3. Models Used

| Model | Purpose |
|---|---|
| BERT | Predicts missing words using [MASK]. |
| DistilGPT-2 | Generates text based on the given input. |
| Flan-T5 | Generates answers based on questions or instructions. |

## 4. Project Features
- Compare three Transformer models in one application.
- Predict missing words using BERT.
- Generate text using DistilGPT-2.
- Answer questions using Flan-T5.
- Provide optional context to all three models.
- Measure response time in milliseconds.
- Evaluate model performance using a Golden Dataset.
- Display API documentation through FastAPI Swagger UI.

## 5. Project Structure

```text
Experiment10/
│
├── app.py
├── requirements.txt
├── golden.json
├── evalkit.py
├── review.py
├── sweep.py
│
└── static/
    └── index.html
```

## 6. Installation and Setup

### Step 1: Clone or Download the Project

Download the project and open its folder in VS Code.

### Step 2: Create a Virtual Environment

```bash
python -m venv venv
```

### Step 3: Activate the Environment

**Windows:**

```bash
venv\Scripts\activate
```

### Step 4: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 5: Run the Application

```bash
uvicorn app:app --reload
```

## 7. Access the Application

After starting the server, open the following URLs:

- **Web Application:** http://127.0.0.1:8000
- **Swagger API Documentation:** http://127.0.0.1:8000/docs
- **Golden Dataset Evaluation:** http://127.0.0.1:8000/golden

## 8. API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | Opens the web application. |
| POST | `/compare` | Compares the outputs of three models. |
| GET | `/golden` | Evaluates the models using predefined questions. |

## 9. Working Process

1. The user enters a question or sentence.
2. BERT receives a sentence containing a `[MASK]` token.
3. DistilGPT-2 receives a question or sentence starting text.
4. Flan-T5 receives a question or instruction.
5. All three models process their respective inputs.
6. The application displays their outputs and response times.
7. The Golden Dataset evaluates the model predictions against expected answers.

## 10. Expected Output

For example:

**Question:** Which data structure uses LIFO order?

- BERT: Predicts the missing word.
- DistilGPT-2: Generates a continuation.
- Flan-T5: Generates an answer.

The application also displays the response time of each model.

## 11. Conclusion

This experiment demonstrates how different Transformer architectures perform natural language processing tasks. BERT is used for masked-word prediction, DistilGPT-2 for text generation, and Flan-T5 for question answering. By comparing their outputs, accuracy on a small predefined dataset, and response times, we can understand their different capabilities.

