# Intelligent-Tool-using-AI-Agent
🤖 TaskPilot – An Intelligent Tool-Using AI Agent built with Python and LLM Function Calling. Automates multi-step tasks using Calculator, Weather, Web Reader &amp; File Writer with execution logs, error handling and a Streamlit UI.
# 🤖 TaskPilot – Intelligent Tool-Using AI Agent

### Turning Natural Language Instructions into Automated Actions

TaskPilot is an intelligent AI-powered assistant designed to understand user instructions, select appropriate tools, execute tasks, and deliver meaningful results.

Instead of simply generating text, TaskPilot can perform real operations using a collection of tools. It follows a multi-step execution process where the AI decides which tool to use, examines the returned results, and continues until the requested task is completed or a safety limit is reached.

## ✨ Key Features

- 🧠 **AI-Powered Decision Making:** Understands natural-language tasks and selects suitable tools.
- 🧮 **Smart Calculator:** Performs mathematical calculations with restricted expression evaluation.
- 🌤️ **Weather Information:** Retrieves current weather information for requested cities.
- 🌐 **Web Page Reader:** Extracts readable content from publicly accessible websites.
- 📁 **Automatic File Generation:** Creates Markdown, TXT, CSV and JSON reports.
- 🔄 **Multi-Step Execution:** Combines multiple tools to complete a single task.
- 🛡️ **Error Handling & Security:** Handles invalid inputs, restricts unsafe file paths and blocks private network destinations.
- 📊 **Execution Logging:** Records model requests, tool calls, results and execution status.
- 🖥️ **Interactive Dashboard:** Provides a simple Streamlit interface to interact with the agent.

## ⚙️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core development |
| OpenAI-compatible API | LLM communication and function calling |
| Ollama | Local LLM support |
| Streamlit | Interactive user interface |
| Requests | HTTP requests |
| BeautifulSoup | Webpage content extraction |
| JSON | Tool schemas and execution logs |
| Unittest | Automated testing |

## 🏗️ System Architecture

```text
              USER
                |
                v
       Natural Language Task
                |
                v
          TASKPILOT AI
                |
                v
       Tool Selection by LLM
                |
       +--------+--------+
       |        |        |
       v        v        v
   Calculator Weather  Web Reader
       |        |        |
       +--------+--------+
                |
                v
           File Writer
                |
                v
       Return Tool Results
                |
                v
       AI Reviews the Results
                |
                v
         Final Response
                |
                v
        Execution Log Saved
```

## 🚀 Example Use Cases

### 1. Automated Bill Generation

**User Instruction:**

Calculate the cost of 8 notebooks at ₹45 each, add 18% tax, and save the bill as a Markdown file.

**Expected operations:**
- Calculate subtotal: ₹360
- Calculate tax: ₹64.80
- Calculate grand total: ₹424.80
- Generate `notebook_bill.md`

### 2. Weather Report Generation

**User Instruction:**

Check the current weather in Vijayawada and save a short weather report.

**Expected operations:**
- Retrieve weather information.
- Process the returned details.
- Generate a weather report file.

### 3. Website Analysis

**User Instruction:**

Read the Python website, extract its page title and calculate how many minutes are in 3.5 hours.

**Expected operations:**
- Extract webpage information.
- Perform the calculation.
- Present the combined results.

## 📸 Project Screenshots

### Tool Execution and File Generation

The bundled project includes an example showing calculator execution and automatic Markdown report creation.

![Agent tool execution](screenshots/03_agent_tool_output.png)

### Automated Test Results

![Agent test results](screenshots/04_agent_test_results.png)

*Note: The bundled test screenshot records 9 passing tests. A fresh complete test run should be performed after installing all requirements.*

## 📂 Project Structure

```text
tool_using_ai_agent/
│
├── app.py
├── requirements.txt
├── .env.example
├── README.md
├── PROJECT_REPORT.md
├── evaluation_log.md
│
├── src/
│   ├── agent.py
│   ├── tools.py
│   ├── llm_client.py
│   ├── config.py
│   ├── tool_definitions.py
│   └── run_logger.py
│
├── tests/
│   ├── test_agent.py
│   └── test_tools.py
│
├── generated_files/
├── logs/
└── screenshots/
```

## 💻 Installation & Setup

### Step 1: Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/tool-using-ai-agent.git
cd tool-using-ai-agent
```

### Step 2: Create a virtual environment

```bash
python -m venv .venv
```

Activate it on Windows:

```bash
.venv\Scripts\activate
```

### Step 3: Install dependencies

```bash
pip install -r requirements.txt
```

### Step 4: Configure the AI model

Create a `.env` file using `.env.example`.

For Ollama:

```env
LLM_PROVIDER=ollama
LLM_MODEL=qwen2.5:7b
LLM_BASE_URL=http://localhost:11434/v1
LLM_API_KEY=ollama
MAX_AGENT_STEPS=8
```

Alternatively, configure an OpenAI-compatible API provider with your own API key.

**Important:** Never upload your `.env` file or API keys to GitHub.

### Step 5: Run the application

```bash
streamlit run app.py
```

Open the local Streamlit URL displayed in the terminal.

## 🧪 Run Automated Tests

```bash
python -m unittest discover -s tests -v
```

The included tests cover calculator operations, unsafe expression rejection, URL restrictions, file-writing validation and mocked agent execution.

## 🔐 Security Considerations

- Restricted mathematical expression evaluation.
- Protection against file path traversal.
- Blocks localhost and private network destinations for webpage reading.
- Validates JSON before saving JSON files.
- Limits agent execution steps.
- Treats webpage content as untrusted input.

## 🎯 Project Objectives

1. Develop an AI agent capable of using external tools.
2. Implement function calling with structured tool definitions.
3. Automate multi-step user tasks.
4. Integrate LLMs with practical Python utilities.
5. Implement error handling and execution monitoring.
6. Build an interactive interface for user interaction.

## 🔮 Future Enhancements

- Add additional tools and integrations.
- Support more advanced planning and task decomposition.
- Introduce persistent conversation memory.
- Improve tool selection and execution accuracy.
- Add document analysis and data visualization.
- Support additional local and cloud-based language models.

## 🏁 Conclusion

TaskPilot demonstrates how Large Language Models can move beyond basic conversational responses and interact with practical tools to complete real-world tasks.

By combining intelligent tool selection, multi-step execution, automated file generation, security checks and execution logging, this project provides a foundation for developing more capable AI agents.

**Built with Python, LLM Function Calling and Streamlit.** 🚀

<img width="1912" height="917" alt="image" src="https://github.com/user-attachments/assets/519fc0e0-1459-46a8-a120-290d6e31fd9f" />



