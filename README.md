# 🚀 LiteLLM Gateway Playground

A hands-on playground and reference implementation demonstrating the power of **LiteLLM**—a lightweight wrapper to call 100+ LLM APIs using the standardized OpenAI format. 

This project shows how to easily bridge multiple AI providers (Gemini, Groq, Amazon Bedrock), handle automatic fallbacks during rate-limits/outages, track token usage and API costs, implement local caching for faster response times, load balance using latency-based routing, and integrate everything seamlessly with **LangChain**.

---

## 🌟 Key Features Demonstrated

- **🔌 Unified Completion API**: Call various models from Gemini, Groq, and Amazon Bedrock using a single, unified syntax instead of provider-specific SDKs.
- **🔄 Automatic Failover & Fallbacks**: Configure fallback models so that if one provider fails (e.g., hitting a rate limit or HTTP 429), LiteLLM automatically routes the request to a backup provider.
- **💰 Token Cost Tracking**: Programmatically calculate the exact cost (in USD) of your inputs and outputs across different models using `completion_cost`.
- **⚡ Local In-Memory Caching**: Save costs and reduce latency by caching responses locally. Repeating identical queries will instantly return from the cache instead of hitting the remote API.
- **⚖️ Smart Routing & Load Balancing**: Load balance queries across multiple API keys/deployments. Demonstrates latency-based routing to automatically select the fastest responder.
- **⛓️ LangChain & LCEL Integration**: Easily combine LiteLLM with LangChain Expression Language (LCEL) using `langchain-litellm` and `ChatLiteLLM`.

---

## 🛠️ Project Structure

- 📓 `litellm.ipynb`: The main Jupyter Notebook containing step-by-step code demonstrations and outputs.
- ⚙️ `.env.example`: A template configuration file showing which environment variables and API keys are required.
- 📦 `requirements.txt`: A list of all python dependencies needed to run the playground.
- 🛡️ `.gitignore`: Configured to exclude local config keys, python caches, and temporary files from being tracked by Git.

---

## 🚀 Setup & Installation

### 1. Clone the Repository
```bash
git clone https://github.com/your-username/your-repo-name.git
cd your-repo-name
```

### 2. Set Up a Virtual Environment (Optional but Recommended)
```bash
# On Windows
python -m venv venv
venv\Scripts\activate

# On macOS/Linux
python3 -m venv venv
source venv/bin/activate
```

### 3. Install Dependencies
```bash
pip install -r requirements.txt
```

### 4. Configure Environment Variables
1. Copy the `.env.example` file to create a `.env` file:
   ```bash
   cp .env.example .env
   ```
2. Open the `.env` file and insert your API credentials for the services you want to use:
   - **Gemini**: `GEMINI_API_KEY`, `GEMINI_API_KEY_2`
   - **Groq**: `GROQ_API_KEY`
   - **AWS Bedrock**: `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_DEFAULT_REGION`

---

## 📓 Running the Playground

Launch Jupyter Lab or Notebook to run the cells:
```bash
jupyter notebook litellm.ipynb
```

Each section in the notebook is self-contained and demonstrates a core aspect of LiteLLM:
1. **Load Keys**: Initializes `python-dotenv` to fetch your keys securely.
2. **Unified API calls**: Calls Gemini and Groq models.
3. **Failover**: Simulates a failover scenario from Gemini to Groq.
4. **Cost Tracking**: Prints out prompt tokens, completion tokens, and real-time API call cost.
5. **Caching**: Compares execution times between the first API call and a second cached call.
6. **Smart Router**: Load balances and performs latency-based routing.
7. **LangChain**: Demonstrates LCEL integration with LiteLLM.

---

## 🤝 Contributing
Contributions, issues, and feature requests are welcome! Feel free to check the issues page if you want to contribute.

## 📄 License
This project is open-source and available under the [MIT License](LICENSE).
