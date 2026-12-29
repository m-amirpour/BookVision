# BookVision — Book Summary Intelligence & Visual Generation

An end-to-end AI and data analysis project that explores book summaries through exploratory data analysis, natural language processing, and text-to-image generation.

## Overview

BookVision brings together multiple areas of artificial intelligence to transform textual book summaries into visual representations.

The project focuses on analyzing book-summary data, preprocessing and cleaning text, generating concise summaries, and using text-to-image models to create corresponding visual content.

## Pipeline

The project is organized around the following stages:

### 1. Data Preprocessing & Exploratory Data Analysis
- Inspect and explore the book-summary dataset.
- Identify and handle missing values.
- Analyze dataset characteristics and summary distributions.
- Visualize relevant findings.

### 2. Natural Language Processing
- Process and clean textual summaries.
- Generate shorter, condensed versions of book summaries.
- Prepare the resulting text for visual generation.

### 3. Text-to-Image Generation
- Transform condensed book summaries into visual representations.
- Use text-to-image models to generate images from textual descriptions.

## Project Structure

```text
BookVision/
├── data/
│   └── datacolab_dataset/
├── notebooks/
├── results/
├── src/
├── Dockerfile
├── docker-compose.yaml
├── requirements.txt
└── README.md
```

## Technologies

- Python
- Natural Language Processing
- Machine Learning
- Computer Vision
- Data Visualization
- Text-to-Image Generation
- Docker

See `requirements.txt` for the Python dependencies.

## Installation

Clone the repository:

```bash
git clone https://github.com/m-amirpour/bookvision.git
cd bookvision
```

Create a virtual environment:

```bash
python -m venv .venv
source .venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

## Usage

Explore the notebooks in the `notebooks/` directory and the implementation in `src/`.

For containerized execution, the repository also includes a `Dockerfile` and `docker-compose.yaml`.

Refer to the project scripts and notebooks for the available execution workflows.

## Project Goals

- Apply NLP techniques to real-world textual data.
- Explore and visualize dataset characteristics.
- Connect language processing with computer vision.
- Experiment with text-to-image generation.
- Build a reproducible, modular AI workflow.

## Author
Muhammad Mahdi Amirpour
**Amir**

[GitHub Profile](https://github.com/m-amirpour)
