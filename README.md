# LinkedIn Profile Matching System

**Data-driven system for analyzing LinkedIn profiles and generating intelligent matches for networking events using profile similarity and vector search.**

---

## **Overview**

This project focuses on collecting, cleaning, and analyzing LinkedIn profile data to build a **similarity-based matching system** for networking events.

The goal is to transform LinkedIn profile data into a structured and searchable format that enables:

- identifying relevant professional profiles  
- comparing individuals based on skills and experience  
- generating meaningful matches for networking events  
- enabling **semantic profile search using a vector database**  

---

## **Problem Statement**

In networking events, participants come from different professional backgrounds such as **students, developers, entrepreneurs, investors, HR professionals, and analysts**.

Finding the right people to connect with is challenging and often done manually.  

This project aims to solve this problem by building a **data-driven system that recommends connections based on profile similarity and professional attributes**.

---

## **Project Objectives**

- Extract structured LinkedIn profile data using MCP  
- Clean and organize the dataset  
- Create meaningful **profile text representations**  
- Generate embeddings for profile similarity  
- Build a **vector database (FAISS)**  
- Enable **semantic search across profiles**  
- Develop a **matching system for networking events**  

---

## **Data Extraction Methodology**

LinkedIn profile data is extracted using the **LinkedIn MCP server** integrated with Claude Desktop.

A structured extraction prompt is used to ensure consistency in the dataset. The prompt enforces:

- fixed column structure  
- standardized category assignment  
- numeric formatting for connections and followers  
- clean and concise text summaries  

The extraction prompt is stored in:

```text
data/raw/linkedin_extraction_prompt.txt

**MCP Tool Source**
This project uses the LinkedIn MCP Server developed by Daniel Stricker.

**GitHub Repository:**
https://github.com/stickerdaniel/linkedin-mcp-server

**MCP Setup Summary**

The MCP tool was configured using Claude Desktop with local MCP server support.

Key setup steps included:

Installing Node.js
Installing Claude Desktop
Installing uv / uvx
Enabling Local MCP Servers
Adding the LinkedIn MCP server configuration
Logging into LinkedIn through MCP
Verifying the MCP server connection

**Tools and Technologies**
Python
Pandas
NumPy
Jupyter Notebook
LinkedIn MCP Server
Claude Desktop
FAISS (Vector Database)
GitHub

**Project Workflow**
LinkedIn URLs
        ↓
MCP Profile Extraction
        ↓
Raw CSV Data
        ↓
Data Cleaning
        ↓
Profile Text Creation
        ↓
Embedding Generation
        ↓
Vector Database (FAISS)
        ↓
Similarity Search
        ↓
Networking Match Recommendations

**Repository Structure**
linkedin-profile-matching-system/
│
├── data/
│   ├── raw/          # raw extracted batches and extraction prompt
│   ├── interim/      # merged but uncleaned dataset
│   ├── processed/    # cleaned dataset
│   └── final/        # final dataset for matching/vector search
│
├── notebooks/        # Jupyter notebooks for each stage
├── scripts/          # reusable Python scripts
├── outputs/          # charts, reports, and results
├── docs/             # project documentation
├── vector_db/        # vector database files
│
├── README.md
├── LICENSE
└── .gitignore

**Expected Outcome**
The final system will:

-identify similar and relevant profiles
-recommend meaningful networking connections
-enable smart search based on profile meaning (not just keywords)
-support event-based professional matching

Author
Naaz Fatima