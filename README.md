# ADK Workspace

A collection of AI agents built with Google's Agent Development Kit (ADK) and Gemini 2.5 Flash during my first exploration of AI agent development.

## Agents

### my_first_agent
A general purpose conversational agent — my first ADK agent.

### my_config_agent (Math Tutor)
A patient algebra tutor that guides students through problem-solving steps rather than giving direct answers. Configured using YAML.

### customer_support_agent
A professional customer support agent with clear role definition and escalation protocols.

### product_extractor
Extracts key product information from unstructured text.

### problem_solver
A strategic problem solver using ADK's BuiltInPlanner with multi-step reasoning and planning capabilities.

### model_comparison
Compares responses across different Gemini model variants.

## Tech Stack

- Python 3.12
- Google ADK
- Gemini 2.5 Flash
- Linux (Ubuntu via WSL)

## Setup

**1. Clone the repository:**
```bash
git clone https://github.com/Hayou-Azizkd/adk-workspace.git
cd adk-workspace
```

**2. Create and activate virtual environment:**
```bash
python3 -m venv .venv
source .venv/bin/activate
```

**3. Install dependencies:**
```bash
pip install google-adk
```

**4. Set up your API key:**
```bash
echo "GOOGLE_API_KEY=your_api_key_here" > my_first_agent/.env
```

**5. Run the web interface:**
```bash
adk web
```

Then open `http://127.0.0.1:8000` in your browser.

## What I Learned

- Building AI agents with Google ADK
- Linux terminal navigation and commands
- Python virtual environments
- REST APIs and testing with cURL
- Git version control and GitHub
- YAML configuration files

## Author

Hayou Abdoul Aziz
Master's student in Computer Science - Data & AI
