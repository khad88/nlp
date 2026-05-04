# Code-NLP

This repository contains the source code for the NLP project.

## Structure

- app.py: Main application file.
- config.py: Configuration settings.
- setup_system.py: System initialization script.
- fix.py: Script for applying fixes.
- evaluator-nlp.ipynb: Jupyter Notebook for NLP evaluation.
- requirements.txt: Python dependencies.
- data/: Directory for storing datasets and related data.
- index/: Directory for search indexing data.
- main/: Main modules directory.
- utils/: Utility scripts and helper functions.

## Installation

1. Create a virtual environment:
   ```bash
   python -m venv venv
   ```
2. Activate the virtual environment:
   - On Windows: `venv\Scripts\activate`
   - On macOS/Linux: `source venv/bin/activate`
3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

## Setup

1. Copy the sample environment configurations to a `.env` file and fill in the required values.
2. Run `setup_system.py` if required for initial system setup:
   ```bash
   python setup_system.py
   ```

## Usage

To start the main application, run:
```bash
python app.py
```
