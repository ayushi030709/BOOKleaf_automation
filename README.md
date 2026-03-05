#  BookLeaf Customer Query AI Automation

An **AI-powered customer support automation workflow** built using **n8n, Groq LLM, and Supabase**.
This system automatically processes customer queries, detects the intent using an LLM, retrieves relevant data, generates a response, and logs the interaction.

---

#  Overview

The **BookLeaf Customer Query Bot** automates the handling of customer queries related to book publishing, status tracking, royalties, and other publishing information.

The workflow receives a query via a webhook, processes it using an LLM to detect the intent, fetches the required information from a database if necessary, generates a response, logs the interaction, and returns the response to the user.

---

#  Key Features

* AI-powered **intent detection**
* **Automated query routing**
* **Database lookup using Supabase**
* **Dynamic response generation using LLM**
* **Query logging for analytics**
* **Webhook-based API integration**
* **Identity resolution using customer email**

---

#  Workflow Architecture

The automation workflow is built in **n8n** and follows this processing pipeline:

```
Webhook Trigger
      ↓
Intent Detection (Groq LLM)
      ↓
JavaScript Processing
      ↓
Confidence Validation
      ↓
Intent Routing (Switch Node)
      ↓
Database Lookup (Supabase API)
      ↓
AI Response Generation
      ↓
Query Logging
      ↓
Webhook Response
```

---

# ⚙️ Technologies Used

| Technology     | Purpose                                |
| -------------- | -------------------------------------- |
| **n8n**        | Workflow automation                    |
| **Groq LLM**   | Intent detection & response generation |
| **Supabase**   | Customer data & query logging          |
| **JavaScript** | Logic processing                       |
| **REST APIs**  | Database communication                 |

---

#  Project Structure

```
BookLeaf-Customer-Query-Bot
│
├── workflow.json
├── README.md
├── screenshots/
│   ├── workflow.png
│   ├── supabase_table.png
│   └── execution_result.png
```

---

# Workflow Explanation

### 1️ Webhook Trigger

Receives incoming customer queries via HTTP POST request.

Example request:

```json
{
  "email": "sara.johnson@xyz.com",
  "query": "What is the status of my book?"
}
```

---

### 2️ Intent Detection (LLM)

A **Groq LLM model** analyzes the query and extracts:

* intent
* confidence score

Example output:

```json
{
 "intent": "book_live_status",
 "confidence": 0.95
}
```

---

### 3️ Confidence Validation

If the intent confidence is below the threshold, the workflow can route the query to fallback handling.

---

### 4️ Intent Routing

A **Switch node** routes the query to the appropriate data source or logic based on detected intent.

Example intents:

* `book_live_status`
* `royalty_status`
* `book_publish_date`
* `general_query`

---

### 5️ Database Lookup

The workflow retrieves customer data from **Supabase** using the provided email.

Example:

```
GET /rest/v1/books?email=eq.sara.johnson@xyz.com
```

---

### 6️ AI Response Generation

A second **LLM chain** generates a human-friendly response based on the retrieved data.

Example response:

```
Hello Sara Johnson,

Your book "My Poetry Book" is currently live and available since October 2, 2025.

Best regards,  
BookLeaf Publishing Support
```

---

### 7️ Query Logging

The interaction is logged into the **Supabase `query_logs` table** for analytics and tracking.

Logged fields:

| Field      | Description         |
| ---------- | ------------------- |
| email      | Customer identifier |
| query      | Original query      |
| intent     | Detected intent     |
| response   | Generated response  |
| created_at | Timestamp           |

---

### 8️ Webhook Response

The generated response is returned to the client application via the webhook response.

Example API response:

```json
{
 "response": "Your book 'My Poetry Book' has been live since October 2, 2025."
}
```

---

# 🧪 Testing the Workflow

To test the automation:

1. Start the workflow in **n8n**
2. Send a POST request to the webhook

Example using **Postman** or **cURL**:

```
POST /webhook/bookleaf-query
```

Body:

```json
{
 "email": "sara.johnson@xyz.com",
 "query": "What is the status of my book?"
}
```

Expected result:

* AI response returned
* Query logged in Supabase

---

#  Example Query Log

| email                                               | query                          | intent           | response                            |
| --------------------------------------------------- | ------------------------------ | ---------------- | ----------------------------------- |
| [sara.johnson@xyz.com](mailto:sara.johnson@xyz.com) | What is the status of my book? | book_live_status | Your book has been live since Oct 2 |

---

#  Security

* API keys stored in headers
* Supabase REST API authentication
* Workflow hosted locally via n8n

---

# 📈 Future Improvements

Possible enhancements:

* Add **multi-channel support** (WhatsApp / Instagram / Email)
* Implement **RAG with vector database**
* Add **customer profile enrichment**
* Create **analytics dashboard for query insights**

---

#  Author

**Ayushi Mishra**

AI/ML Intern
Interested in **AI automation, LLM applications, and workflow orchestration**.

---

# 📜 License

This project was developed as part of a **technical assignment / demonstration of AI automation capabilities**.
