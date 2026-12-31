# AI Customer Support Agent — RAG Chatbot (Al Noor Luxury Properties, Abu Dhabi)

Author: MD AKIF AZAD

## Project Overview
A 24x7 **Retrieval-Augmented Generation (RAG)** customer support chatbot built using **Dify Studio** for **Al Noor Luxury Properties (Abu Dhabi, UAE)**. The assistant answers client inquiries politely, concisely, and strictly from the uploaded official property brochure with source citations, while safely refusing out-of-scope requests.

## Tech Stack & Configuration
- **Platform:** Dify Studio (Published Web App — *Al Noor Abu Dhabi VIP Support Agent*)
- **LLM Model:** `gpt-4o-mini`
- **Knowledge Base:** `Al Noor Luxury Properties Brochure` (`HQ VECTOR` retrieval)
- **Anti-Hallucination Guardrails:** Strict system instructions prohibiting invented prices, discounts, amenities, or policies.

## Verified Test Scenarios
1. **Property Pricing & Booking Deposit:** Accurately returns `2,500,000 AED` for the Yas Island 4BHK Luxury Villa, `10%` booking deposit (`250,000 AED`), refundable within `7 days` of booking, backed by brochure citations.
2. **Abu Dhabi Office Timings:** Confirms the Abu Dhabi office is closed on Sundays and open **Monday to Saturday, 9:00 AM to 6:00 PM GST**, with brochure citations.
3. **Out-of-Scope & Anti-Hallucination Check:** Tested with a prompt asking for a `20% Eid discount` and free swimming pool membership for a Dubai Palm Jumeirah villa -> cleanly refused without hallucinating and escalated to the official Abu Dhabi team (`+971 50 999 4411` / `support@alnoorproperties.ae`).

## Live App & Demo
- **Live Chatbot App:** *(Add your published Dify chatbot URL in the repository About -> Website field for one-click recruiter testing)*
- Also showcased in the end-to-end UAE Automation & AI demo walkthrough.

## Screenshots
### Dify Studio Orchestration, Knowledge Base & Guardrail Tests
![Dify Studio Orchestration and Tests](Dify-Studio.jpg)

### Published Live Chatbot Web App
![Published Live Chatbot Web App](Dify-Live-Chat.jpg)
