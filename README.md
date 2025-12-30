# Security-Agent-

# 🟣 Purple Team AI (The "Thinking" Cybersecurity Agent)

I built a context-aware AI Consultant that bridges the gap between Attackers (Red Team) and Defenders (Blue Team).

## 🤔 What Did I Build?

Most AI tools are generic—they hallucinate or give Wikipedia-style answers. I wanted something that actually thinks like a security engineer.

Purple Team AI is a locally-hosted RAG (Retrieval-Augmented Generation) application. It doesn't just guess answers; it consults a curated library of professional cybersecurity books (which I fed into its vector database) before speaking.

It uses Google Gemini 1.5 as the brain, but with a twist: I engineered a custom "Thought Process" layer. Before giving a final answer, the AI has a hidden internal monologue where it analyzes the intent, chooses a Red or Blue perspective, and plans the response.

# 🚀 What Does It Do?

It Reads My Library:
I built an ingestion engine that reads PDFs from a structured library (/red_team, /blue_team, /general). It categorizes knowledge so it knows the difference between an exploit guide and an incident response manual.

It "Thinks" Before Speaking:
Unlike standard chatbots, this agent pauses to reason. You can actually see its internal logic in the UI. It breaks down complex attack vectors step-by-step before summarizing them for the user.

True Purple Teaming:
It handles the full lifecycle of a vulnerability:

Red Team Mode: "How do I exploit this SQL Injection?" -> Gives payload & methodology.

Blue Team Mode: "How do I detect this specific payload in Splunk?" -> Gives regex & log patterns.

## 💡 How Is It Useful?

No More Hallucinations: Because it's grounded in real books (OWASP, PortSwigger, Blue Team Handbook), it cites actual sources instead of making things up.

Context Switching: It effectively simulates having a Senior Pentester and a Senior SOC Analyst in the same room. You get the attack and the defense in one answer.

Privacy & Speed: It runs locally on my machine using ChromaDB for memory, so my data stays private, but it connects to Gemini Flash for lightning-fast inference.


<img width="1920" height="1080" alt="Screenshot from 2025-12-24 01-50-30" src="https://github.com/user-attachments/assets/464fcfaa-69a7-4e74-8df7-fc9023a85516" />

🛠️ The Tech Stack

I built this from scratch using:

The Brain: Google Gemini 1.5 Flash (via langchain-google-genai)

The Memory: ChromaDB (Vector Store for storing book chunks)

The Interface: Streamlit (Custom Dark Mode UI with Chat History)

The Logic: LangChain (Orchestrating the "Thinking" prompt chain)

Ingestion: pypdf & unstructured (For parsing complex PDF layouts)

This project was built to demonstrate how RAG agents can be specialized for high-stakes domains like Cybersecurity.
