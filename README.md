# Source Code Analysis using Generative AI

An AI-powered source code analysis tool that enables users to analyze repositories, understand code structure, and receive natural language explanations using Large Language Models (LLMs).

## Features

* Source code repository analysis
* Natural language code explanations
* Semantic code understanding using embeddings
* Context-aware question answering
* Flask-based web interface
* Powered by Gemini AI and ChromaDB

## Tech Stack

* Python
* LangChain
* Flask
* ChromaDB
* Vertex AI (Gemini)
* Vector Embeddings

## Installation

### Clone the repository

```bash
git clone https://github.com/007Prithviraj/Source-Code-Analysis.git
cd Source-Code-Analysis
```

### Create a virtual environment

```bash
conda create -n sourcecodeai python=3.10 -y
conda activate sourcecodeai
```

### Install dependencies

```bash
pip install -r requirements.txt
```

### Configure Environment Variables

Create a `.env` file in the root directory:

```ini
project_id="YOUR_PROJECT_ID"
region="YOUR_REGION"
```

### Run the application

```bash
python app.py
```

Open:

```bash
http://localhost:5000
```

## Project Structure

```text
src/
templates/
static/
db/
research/
app.py
requirements.txt
```

## Author

Prithviraj Dwivedy
