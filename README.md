🤖 AI Chatbot (Ai Chatbot.json)
This workflow sets up a dynamic, web-enabled conversational agent using an AI Agent powered by Google Gemini. Its core purpose is to provide intelligent, factual, and informative responses by selectively employing tools based on the user's input.

Key Components:
Chat Here (Chat Trigger): This is the starting point, listening for incoming chat messages to begin the conversation.

AI Agent (Langchain Agent): The central decision-maker. It directs the workflow, deciding whether to answer directly or use an available tool. Its system message defines a clear persona: a professional, friendly, and informative n8n assistant that must use tools for factual/web information and calculations.

Gemini (Language Model): The primary language model that the AI Agent uses for reasoning and generating responses.

Memory (Memory Buffer Window): Maintains conversation context by storing the last few exchanges, allowing the AI Agent to understand follow-up questions.

Calculator (Langchain Tool): Used for solving numerical or mathematical problems.

SerpAPI (Langchain Tool): Used to search for factual, up-to-date, or web-based information, ensuring the chatbot's knowledge is current.
