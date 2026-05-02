# Singlish to Sinhala Transliteration Accuracy Testing

## Project Description

This project is for IT3040-ITPM Assignment 1 (Option 1: Transliteration Accuracy Testing). It automates 50 test cases to evaluate the accuracy of chat-style Singlish to Sinhala transliteration on the target website.

## Prerequisites

- Python 3.11 or 3.12
- Google Chrome
- Playwright

## Installation Guide

1. Clone the repository:
   ```bash
   git clone <your-repo-url>
   cd <your-repo-folder>
   ```
2. Install dependencies:
   ```bash
   pip install playwright openpyxl
   ```
3. Install Playwright browsers:
   ```bash
   playwright install
   ```

## How to Run the Automation

Use the exact command below:

```bash
python test_automation.py --excel "Assignment 1 - Test cases.xlsx" --url "https://www.pixelssuite.com/chat-translator" --wait-ms 5000 --type-delay-ms 80 --slow-mo-ms 200 --save-every 1 --keep-open
```

## Project Structure

- `test_automation.py` - Main Playwright automation script
- `Assignment 1 - Test cases.xlsx` - Excel file with 50 test cases

## Author Details

- Name: THARUKA NAK
- Registration Number: IT23447370
