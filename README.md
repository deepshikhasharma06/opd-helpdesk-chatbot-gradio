# Day 1 – Your First Hospital Chatbot

## Project Overview

This project demonstrates the fundamentals of Generative AI, Large Language Models (LLMs), and Prompt Engineering through a practical hospital chatbot application.

The notebook explores how AI models process language, how prompts influence responses, and how to build a functional hospital OPD Help Desk chatbot using Gemini API and Gradio.

**Course:** MBA Healthcare – Prompt Engineering, AI & ML  
**Institution:** Chitkara Business School  
**Lab Duration:** Approximately 90 minutes  
**Tools:** Google Colab, Gemini API, Python, Gradio

## Project Files

| File | Description |
|---|---|
| Day1_Your_First_Hospital_Chatbot.ipynb | Main Google Colab notebook containing practical exercises and chatbot implementation. |
| prompt_log_day1.csv | Stores prompts and AI-generated responses. |
| prompt_library_day1.csv | Stores reusable prompts created in Prompt Studio. |
| notebooklm_source_pack_day1.md | Exported lab notes for NotebookLM. |

## Objectives

- Understand how Large Language Models work.
- Measure tokens in English, Hindi, and Punjabi.
- Understand the effect of temperature on AI responses.
- Compare weak and strong zero-shot prompts.
- Identify AI hallucinations.
- Develop a functional hospital chatbot.
- Practise prompt optimisation using Prompt Studio.
- Compare Gemini, ChatGPT, and Claude responses.

## Technologies Used

- Python
- Google Colab
- Gemini API
- Gradio
- Pandas
- Google GenAI SDK
- NotebookLM

## Key Concepts

### 1. Tokenisation

Measures how text is divided into tokens by an AI model.

The notebook compares the token usage of the same hospital instruction in:
- English
- Hindi
- Punjabi

### 2. Temperature

Temperature controls the variability of AI-generated responses.

The notebook tests three temperature values:

- 0.0 – More consistent responses.
- 0.7 – More variation.
- 1.5 – Greater variation and creativity.

### 3. Zero-Shot Prompting

Zero-shot prompting allows AI to perform a task without providing example input-output pairs.

The notebook compares weak and strong prompts using the R-T-C-F-C framework:

- Role
- Task
- Context
- Format
- Constraints

### 4. AI Hallucination

An AI hallucination occurs when a model generates incorrect or unsupported information.

The notebook tests this by asking Gemini for published Indian studies on OPD waiting times and verifying the references through Google Scholar or PubMed.

## Hospital Chatbot – Sunrise OPD Help Desk

The main practical outcome is a working chatbot for a fictional hospital named **Sunrise Multispeciality Hospital, Mohali**.

### Chatbot Features

- OPD timings
- Available departments
- Consultation fees
- Appointment booking information
- Insurance desk information
- Parking information
- Emergency contact information
- English, Hindi, and Punjabi responses

### Safety Features

- Does not provide medical diagnoses.
- Does not recommend medicines or dosages.
- Directs emergency cases to emergency services.
- Avoids collecting sensitive patient information.
- Answers using only the supplied hospital information.
- Admits when information is unavailable.

## Prompt Studio

The notebook includes a Gradio-based Prompt Studio with four tabs:

1. Build and Chat – Create and test a chatbot.
2. A/B Testing – Compare weak and strong prompts.
3. Prompt Library – Save reusable prompts.
4. Export – Generate a source pack for NotebookLM.

## Practical Missions

| Mission | Activity |
|---|---|
| Mission 1 | Explain Average Length of Stay (ALOS). |
| Mission 2 | Compare token usage across languages. |
| Mission 3 | Experiment with temperature settings. |
| Mission 4 | Compare five weak and strong zero-shot prompts. |
| Mission 5 | Identify AI hallucinations. |
| Mission 6 | Build the Sunrise OPD Help Desk chatbot. |
| Mission 7 | Complete a three-LLM comparison. |

## Three-LLM Comparison

The notebook uses three common healthcare-related questions to compare Gemini with previous Claude and ChatGPT responses.

Topics include:

- Ayushman Bharat Digital Mission and ABHA ID.
- NABH patient safety standards.
- Indian studies on OPD waiting times.

Responses are evaluated based on accuracy, depth, and citation reliability.

## NotebookLM Integration

The notebook also demonstrates how to:

- Export prompt logs.
- Create a Markdown source pack.
- Upload the source pack to NotebookLM.
- Generate grounded explanations and quizzes.
- Compare AI responses with source-based information.

## Expected Learning Outcomes

After completing this lab, students should be able to:

- Understand tokenisation and temperature.
- Write structured zero-shot prompts.
- Recognise unsupported AI-generated information.
- Build a basic AI-powered chatbot.
- Use Gradio to create an interactive interface.
- Apply AI responsibly in healthcare operations.

## Conclusion

This project demonstrates the practical application of Generative AI and Prompt Engineering in healthcare management.

By combining Gemini API, Python, and Gradio, the project creates a functional OPD Help Desk chatbot while highlighting the importance of prompt quality, response accuracy, data privacy, and responsible AI usage.
