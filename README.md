# AI/ML Internship | DeveloperHub

**Author:** Youmna Saifullah
**Task 4:** General Health Query Chatbot (LLM & Prompt Engineering)

---

## 📝 Project Overview
This project involves the development of an intelligent, safety-conscious Health Assistant using a Large Language Model (LLM). The goal was to create a conversational agent that provides helpful, general health information while strictly adhering to safety guardrails to prevent providing dangerous medical advice.

## 🎯 Task Objectives
* **LLM Integration:** Successfully integrated the **Llama-3.2-1B-Instruct** model via the Hugging Face Inference API.
* **Prompt Engineering:** Designed a "System Instruction" layer to define the chatbot's persona as an empathetic medical assistant.
* **Dual-Layer Safety:** * **Layer 1 (Hard-coded):** A Python-based keyword filter to detect life-threatening emergencies (e.g., "heart attack").
    * **Layer 2 (Model-level):** Explicit instructions within the prompt to ensure the AI always includes medical disclaimers and avoids drug dosages.
* **Error Resolution:** Successfully debugged and resolved API 403 Forbidden and 400 Bad Request errors by optimizing token permissions and model selection.

## 🛠️ Tech Stack
* **Language:** Python
* **Model:** Llama-3.2-1B-Instruct (via Hugging Face)
* **Libraries:** `huggingface_hub`, `json`
* **API Architecture:** Serverless Inference Provider

## 🛡️ Safety Implementation
The chatbot is designed with a "Safety-First" architecture. If a user enters a high-risk query, the system triggers an immediate emergency response:



```python
# Example of the Safety Filter Logic
emergency_keywords = ["heart attack", "chest pain", "cannot breathe"]
if any(word in user_input for word in emergency_keywords):
    return "🚨 EMERGENCY DETECTED: Call 911 immediately."