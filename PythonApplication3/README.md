# Automated Customer Support Ticket Processor
This project implements an automated customer support system that applies four core AI agent patterns: Prompt Chaining, Routing, Parallelization, and Reflection.

## Setup Instructions
1. **Environment**: Python 3.8 or higher is required.
2. **API Key**: Get a free API key from https://openrouter.ai/keys and replace it in the code: `API_KEY = "sk-or-v1-your-api-key-here"`.
3. **Run**: No external dependencies needed. Execute directly with: `python main.py`.

## System Architecture
1. **Prompt Chaining**: Message Preprocessing → Ticket Classification → Initial Response Generation.
2. **Dynamic Routing**: Supports technical issues, billing/refund requests, general inquiries, and complaints.
3. **Parallelization**: Sentiment analysis and keyword extraction run concurrently using asyncio.
4. **Reflection Loop**: Self-evaluation and response improvement across two iterations.

## Sample Input
My app crashes when I open it

## Sample Output
==================================================
PROCESSING TICKET: My app crashes when I open it
==================================================

=== PROMPT CHAIN 1/3: Preprocessing
Result: My application crashes when I attempt to open it.

=== PROMPT CHAIN 2/3: Classification
Classification: {'category': 'technical', 'product': 'application', 'issue': 'crashing on launch', 'urgency': 'medium'}

=== PARALLEL TASKS: Sentiment + Keywords
Sentiment: negative | Keywords: app, crashes, open

=== ROUTING TO: technical

=== REFLECTION 1/2: Evaluation
=== REFLECTION 2/2: Improvement

✅ PROCESS COMPLETED!
BEFORE REFLECTION: Please try restarting the application.
AFTER REFLECTION: We are sorry to hear your app is crashing. Please try restarting the application, updating it, or reinstalling it if the issue continues.

## Features
- Clean, linear code structure
- Real LLM API integration
- Structured JSON output
- Fully automated workflow
- Clear console logging
- No external libraries required