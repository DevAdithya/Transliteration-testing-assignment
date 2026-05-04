# Transliteration Accuracy Testing – Assignment 1

## Setup Instructions

1. Install Python (3.10 or higher)

2. Install dependencies:
pip install -r requirements.txt

3. Install Playwright browsers:
playwright install

## How to Run

Run the automation script:

python test_automation.py --input-col "Input" --expected-col "Expected Output" --wait-ms 7000 --type-delay-ms 60 --retries 10

## Project Description

This project tests the accuracy of the Chat Sinhala Transliteration system by identifying incorrect outputs for Singlish inputs.

The script:
- Reads test cases from Excel
- Sends inputs to the website
- Captures actual outputs
- Compares with expected outputs
- Marks results as PASS or FAIL