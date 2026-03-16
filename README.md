# RAG_agentforce-ai-beauty-product-recommendation
AI-powered Beauty Product Recommendation Agent built using Salesforce Agentforce, Data Cloud, Retrieval Augmented Generation (RAG), and Einstein Studio prediction models to deliver personalized skincare recommendations and purchase probability insights.

# AI Beauty Product Recommendation Agent using Salesforce Agentforce

## Overview

This project demonstrates an AI-powered Beauty Product Recommendation Agent built using Salesforce Agentforce, Data Cloud, Retrieval Augmented Generation (RAG), and Einstein Studio.

The system retrieves customer skin profile data and recommends suitable beauty products based on skin type, skin concerns, and product compatibility. Additionally, the system uses an Einstein Studio prediction model to estimate the probability that a customer will purchase a recommended product.

This project showcases how modern Salesforce AI technologies can be combined to build intelligent recommendation systems.

---

## Demo Video

Project demonstration video:


Agent Working Demo:
https://www.linkedin.com/feed/update/urn:li:activity:7438463931314221056/

Prediction Demonstration :
https://www.linkedin.com/feed/update/urn:li:activity:7438467862811279360/

Google Doc:
https://docs.google.com/document/d/1rvadoD2r3VIOuRMbc1h1e18EQFp4Z7I-sNJYIQaTrEc/edit?usp=sharing

---

## Problem Statement

Beauty brands often struggle to provide personalized skincare recommendations for customers. Traditional product suggestions do not consider individual skin profiles or the likelihood of purchase.

This project solves that problem by creating an AI-driven recommendation system that:

- Retrieves customer skin profile data
- Finds relevant beauty products
- Generates personalized recommendations
- Predicts purchase probability

---

## Solution Architecture

The system uses a Retrieval Augmented Generation (RAG) architecture combined with predictive AI.

Workflow:

Customer Name Input  
↓  
Customer Profile Retrieval from Data Cloud  
↓  
Beauty Product Retrieval using Vector Search Index  
↓  
LLM Reasoning via Prompt Template  
↓  
Product Recommendation Generation  
↓  
Einstein Studio Prediction Model calculates Purchase Probability

---

## Technologies Used

Salesforce Agentforce

Salesforce Data Cloud

Retrieval Augmented Generation (RAG)

Vector Search Index

Salesforce Prompt Builder

Einstein Studio Prediction Models

Salesforce CRM Custom Objects

Large Language Models (LLM)

---

## Key Features

Customer Skin Profile Retrieval

Vector Search based Product Knowledge Retrieval

AI-powered Personalized Product Recommendation

Purchase Probability Prediction using Einstein Studio

Agentforce AI Agent Integration

Retriever-based knowledge grounding with citations

---

## Data Model

Two custom objects were used to store the data.

Customer Profile Object

Stores customer skincare attributes including:

Skin Type  
Skin Concerns  
Hydration Level  
Sensitivity Level  
Age Group  

Beauty Product Object

Stores product information including:

Product Name  
Product Category  
Skin Type Suitability  
Key Ingredients  
Product Benefits  
Texture Type  
Recommended Age Group  
SPF Level  

---

## Data Cloud Implementation

The project uses Salesforce Data Cloud to ingest and organize data.

Key components implemented:

Data Streams

Custom Data Model Objects

Data Lake Objects

Vector Search Index

Retriever Configuration

This allows semantic search and intelligent product retrieval.

---

## Agentforce Implementation

Agentforce was used to build the AI recommendation agent.

Components used:

Agent Topics

Agentforce Data Library

Custom Retrievers

Prompt Templates

LLM-based reasoning

The agent retrieves customer data and product knowledge before generating recommendations.

---

## Einstein Studio Prediction Model

A predictive AI model was built using Einstein Studio.

Model Purpose:

Predict the probability that a recommended beauty product will be purchased by the customer.

Training Dataset:

Customer skin profile data

Product attributes

Purchase behavior

The model outputs a purchase prediction score.

---

## Retrieval Augmented Generation (RAG)

The project uses a RAG architecture to combine:

Structured customer data

Product knowledge

LLM reasoning

This enables the agent to generate accurate and personalized recommendations.

---

## Future Improvements

Customer 360 Identity Resolution

Real-time personalization

Campaign segmentation

Agent automation actions

Multi-retriever orchestration

---

## Author

Anuj Singh

Salesforce Developer exploring AI, Agentforce, and Data Cloud technologies.

LinkedIn Profile  
https://www.linkedin.com/in/anuj-singh-0a1943288/

---
