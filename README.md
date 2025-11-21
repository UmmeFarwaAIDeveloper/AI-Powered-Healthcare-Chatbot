AI Healthcare Chatbot – n8n Workflow

A simple automated workflow that powers an AI-driven healthcare chatbot using n8n, Google Gemini, and a Vector Store.

1. Overview

This chatbot reads your healthcare FAQ file, processes it, and provides instant, accurate responses through an embedded chat widget.

2. Features

Loads FAQ file automatically from Google Drive

Extracts and processes text into AI-usable chunks

Generates embeddings using Google Gemini

Stores data in a Vector Store for fast retrieval

Responds to user queries via an AI Agent

Embeddable chat interface for any website/app

3. How It Works

User sends a message

Workflow downloads and loads the FAQ file

Text is split and converted into embeddings

Vector Store returns the most relevant info

AI Agent generates a natural response

Chatbot replies instantly

4. Setup Steps

Install n8n

Add Google Drive + Gemini API credentials

Import the workflow JSON

Add your FAQ file to Google Drive

Activate the workflow

5. Benefits

Instant 24/7 responses

Accurate, consistent answers

Reduced manual support workload

Easy updates—just edit the FAQ file

Scalable for large user bases

Suitable for healthcare, education, HR, customer service, insurance, and more

Feel free to fork the repo, make changes, or submit a pull request.

You can watch the full workflow demonstration here: (https://drive.google.com/file/d/1GLNDYdrGw9dHzx4esf_g4AiQgZXFFvnO/view?usp=sharing)




6. License

MIT License.
