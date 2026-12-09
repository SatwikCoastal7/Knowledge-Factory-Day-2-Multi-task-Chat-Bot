# Knowledge-Factory-Day-2-Multi-task-Chat-Bot

# 🤖 Groq AI Python Chatbot

A simple, interactive AI chatbot built using Python and the Groq API. This chatbot uses the `openai/gpt-oss-120b` model to generate clear and concise responses to user queries.

The application runs in the terminal and allows users to interact with the AI continuously until they type `exit`.

## 🚀 Features

- Interactive command-line chatbot.
- Powered by Groq API.
- Uses the `openai/gpt-oss-120b` language model.
- Continuous conversation loop.
- Simple and beginner-friendly Python implementation.
- Environment variable support using `python-dotenv`.
- Configurable response generation parameters.

## 🛠️ Technologies Used

- **Python** – Programming language.
- **Groq API** – AI inference platform.
- **Groq Python SDK** – API integration.
- **python-dotenv** – Environment variable management.

## 📂 Project Structure

```text
Groq-AI-Chatbot/
│
├── main.py           # Main chatbot application
├── .env              # API key configuration
├── .gitignore        # Files excluded from Git
├── requirements.txt   # Project dependencies
└── README.md         # Project documentation
```

## 📋 Prerequisites

Before running this project, ensure you have:

- Python 3.9 or higher
- A Groq API key
- Internet connection

## ⚙️ Installation and Setup

### Step 1: Clone the Repository

```bash
git clone https://github.com/your-username/Groq-AI-Chatbot.git
```

Navigate to the project directory:

```bash
cd Groq-AI-Chatbot
```

### Step 2: Create a Virtual Environment

```bash
python -m venv venv
```

Activate the virtual environment.

**Windows:**

```bash
venv\Scripts\activate
```

**Linux / macOS:**

```bash
source venv/bin/activate
```

### Step 3: Install Dependencies

```bash
pip install groq python-dotenv
```

### Step 4: Configure API Key

Create a `.env` file in the project directory and add your Groq API key:

```env
GROQ_API_KEY=your_groq_api_key_here
```

Get your API key from:

https://console.groq.com/keys

### Step 5: Run the Application

```bash
python main.py
```

## 💻 Usage

Once the application starts, enter your questions in the terminal.

**Example:**

```text
User: What is Python?
Python is a high-level, interpreted programming language known for its simplicity and readability.

User: What is machine learning?
Machine learning is a branch of AI that enables systems to learn patterns from data and make predictions.

User: exit
```

Type `exit` to terminate the chatbot.

## 🧠 Model Configuration

The chatbot uses the following parameters:

| Parameter | Value | Description |
|---|---|---|
| Model | openai/gpt-oss-120b | AI language model |
| max_tokens | 100 | Maximum generated tokens |
| temperature | 0.7 | Controls response creativity |
| top_p | 0.9 | Controls token sampling |
| System Prompt | Python Assistant | Defines chatbot behavior |

## 📦 Requirements

Create a `requirements.txt` file with:

```text
groq
python-dotenv
```

Install dependencies using:

```bash
pip install -r requirements.txt
```

## 🔒 Security

- Store your API key in the `.env` file.
- Never expose your API key publicly.
- Do not upload your `.env` file to GitHub.
- Add `.env` and `venv/` to `.gitignore`.

Example `.gitignore`:

```text
.env
venv/
__pycache__/
```

## 🔮 Future Enhancements

- Maintain conversation history.
- Add a graphical user interface using Streamlit.
- Implement chat memory.
- Add support for multiple AI models.
- Integrate voice input and output.
- Add response streaming.

## 👨‍💻 Author

**Satwik Reddy**

Python | Artificial Intelligence | Machine Learning

## 📄 License

This project is intended for educational and learning purposes.
