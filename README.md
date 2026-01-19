# IntentHQ Automated Prospect Presentation Generator

## Overview
This project automates the creation of tailored sales presentations for IntentHQ prospects. It uses a **Multi-Agent RAG architecture** to combine real-time market data (Google Search/News) with IntentHQ's internal value propositions (Vectorized Website Data).

## Architecture
The system is orchestrated via **n8n** and consists of two main workflows:

1.  **Knowledge Ingestion (RAG):**
    * Scrapes `intenthq.com` sitemap.
    * Cleans and chunks text.
    * Generates metadata (Summary, Audience) using LLMs.
    * Stores vectors in **Pinecone**.

2.  **Presentation Generator:**
    * **Trigger:** Sales agent submits a form (Company Name).
    * **Research:** Parallel search via **SerpAPI** (Google + News) with strict domain filtering.
    * **Retrieval:** Queries **Pinecone** for IntentHQ solutions relevant to the prospect's news.
    * **Synthesis:** GPT-4o acts as a "Strategy Consultant" to map prospect pain points to IntentHQ solutions.
    * **Generation:** Uses `batchUpdate` on the **Google Slides API** to generate a branded deck.
    * **Delivery:** Emails the final PDF to the agent.

## Live Demo
You can test the system directly using the production form link below. No installation is required.

**[Click Here to Access the Sales Pitch Generator Form](https://atharvaagrawal.app.n8n.cloud/form/7ed42c2a-36d0-4354-9e78-09c4c71400e9)**

**Instructions for Testing:**
1.  Open the link above.
2.  **Company Name:** Enter a well-known public company (e.g., *Nike*, *HSBC*, *Spotify*, *Gymshark*).
3.  **Email:** Enter your email address to receive the PDF.
4.  **Wait Time:** Please allow **1-2 minutes** for the AI agents to research, synthesize, and generate the deck. You will receive an email with the PDF attachment shortly.

## Tools Used
* **Orchestration:** n8n
* **LLM:** OpenAI (GPT-4o, text-embedding-3-small)
* **Vector DB:** Pinecone
* **Search:** SerpAPI
* **Document:** Google Slides & Drive API

## How to Run (Local Setup)
If you wish to run the workflows in your own n8n instance:

1.  Import the JSON files from the `/workflows` folder into n8n.
2.  Set up the required credentials:
    * **OpenAI API**
    * **Google Cloud** (Drive, Slides, Gmail)
    * **Pinecone**
    * **SerpAPI**
3.  Run the **Ingestion Workflow** once to populate the Vector DB.
4.  Open the **Generator Workflow** and click "Test URL" on the Form Trigger.