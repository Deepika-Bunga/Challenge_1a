# 🧠 Adobe India Hackathon – Challenge 1A

This project extracts a **structured outline (H1–H4)** and a **meaningful title** from PDF documents using a combination of:

- Table of Contents (TOC)
- Heuristics (font size, keyword patterns, uppercase logic)

It saves the results in structured JSON format — ideal for summarization, search indexing, or intelligent document processing.

---

## 🛠️ Tech Stack

| Component         | Tool/Library       |
|------------------|--------------------|
| Language         | Python 3.10+       |
| PDF Parsing      | [PyMuPDF (fitz)](https://pymupdf.readthedocs.io) |
| Heuristics       | Python `re` module |
| Output Format    | JSON               |
| Docker Support   | ✅ Yes             |

---

## 📁 Folder Structure

project/
│
├── main.py # Main runner script
├── utils.py # Title + heading detection (no TOC)
├── extract_outline.py # TOC-based heading extractor
├── extract_headings.py # Alternate heading extractor (optional)
├── Dockerfile # Docker config
├── requirements.txt # Python dependencies
│
├── input/ # Input PDFs
│ ├── file01.pdf
│ ├── file02.pdf
│ ├── file03.pdf
│ ├── file04.pdf
│ ├── file05.pdf
│
└── output/ # Output JSONs
├── file01.json
├── file02.json
├── file03.json
├── file04.json
├── file05.json


---

## ⚙️ How It Works

1. Each `.pdf` in the `input/` folder is processed.
2. If a **TOC (Table of Contents)** is found, it’s parsed using PyMuPDF’s `get_toc()`.
3. If no TOC exists:
   - It uses font size, capitalization, and patterns to detect headings.
4. A **meaningful title** is extracted from:
   - Metadata (if available), or
   - The largest font text on the first page.
5. The result is saved to the `output/` directory as JSON.

---

## 🚀 How to Run the Project

### ✅ Option 1: Local (Recommended for Development)

#### Step 1: Create a Virtual Environment

```bash
python -m venv venv

Activate the Environment
Windows:

.\venv\Scripts\activate
macOS/Linux:

source venv/bin/activate

Install Dependencies:
    pip install -r requirements.txt

run the program:
    python main.py

Build Docker Image
    docker build -t pdf-outline-extractor .

Run the Docker Container

# PowerShell (Windows)
docker run --rm -v "${PWD}:/app" pdf-outline-extractor

# CMD (Windows)
docker run --rm -v "%cd%:/app" pdf-outline-extractor

# Linux/macOS
docker run --rm -v "$(pwd):/app" pdf-outline-extractor

After running the docker the output will be generated.