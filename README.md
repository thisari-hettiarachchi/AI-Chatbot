<img width="1672" height="941" alt="chatbot" src="https://github.com/user-attachments/assets/cb5dee6e-a1ff-464c-8a65-88801a4a7ab5" />


## 🤖 AI Chatbot – Gemini API (Tkinter)

A desktop-based AI chatbot developed using **Python and Tkinter**, powered by Google's **Gemini 2.0 Flash API**. It features a modern chat interface that allows users to ask questions and receive AI-generated responses in real time while maintaining conversation context.

## ✨ Features

- 💬 **Interactive Chat Interface** – Communicate with Gemini through a clean desktop application.
- 🧠 **AI-Powered Responses** – Generate intelligent responses using Google's Gemini API.
- 🔑 **Secure API Configuration** – Store API keys in environment variables using `.env`.
- 📜 **Scrollable Chat History** – View previous messages within the conversation.
- ⌨️ **Quick Message Sending** – Send messages using the Enter key or the Send button.
- ⏳ **Typing Indicator** – See when the AI is generating a response.
- 🎨 **Modern UI Design** – Enjoy a clean and user-friendly Tkinter interface.
- 🧾 **Conversation Context** – Maintain chat history to support contextual conversations.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core application development |
| Tkinter | Desktop graphical user interface |
| Google Gemini API | AI-powered response generation |
| Requests | HTTP communication with the API |
| python-dotenv | Environment variable management |

## 📁 Project Structure

```text
AI-Chatbot/
├── assets/              # Application assets (if included)
├── .env                 # Gemini API key configuration
├── .env.example         # Example environment configuration
├── .gitignore
├── main.py              # Main application entry point
├── requirements.txt     # Python dependencies
└── README.md
```

*Adjust the structure above to match the actual files in your repository.*

## ⚙️ Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/AI-Chatbot.git
cd AI-Chatbot
```

### 2. Create a Virtual Environment (Recommended)

```bash
python -m venv venv
```

Activate it:

**Windows**
```bash
venv\Scripts\activate
```

**macOS / Linux**
```bash
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

If a requirements file is not available:

```bash
pip install requests python-dotenv
```

### 4. Configure the Gemini API Key

1. Obtain an API key from [Google AI Studio](https://aistudio.google.com/).
2. Create a `.env` file in the project root.
3. Add your API key:

```env
GEMINI_API_KEY=your_gemini_api_key
```

**Important:** Never commit your `.env` file or expose your API key publicly. Add `.env` to `.gitignore`.

### 5. Run the Application

```bash
python main.py
```

## 🔐 Security Notes

- Keep API credentials in environment variables.
- Never upload your actual `.env` file to GitHub.
- Use `.env.example` to document the required configuration without exposing secrets.
- Avoid sharing API keys in screenshots, source code, or public repositories.

## 🚀 Future Enhancements

- 💾 Save and restore previous conversations.
- 🗂️ Support multiple chat sessions.
- 🌓 Add light and dark themes.
- 📋 Add copy-response functionality.
- 📎 Support file and image inputs.
- 🔊 Introduce voice-based interaction.

## 🤝 Contributing

Contributions, suggestions, and improvements are welcome!

1. Fork the repository.
2. Create a feature branch.
3. Commit your changes.
4. Push your branch.
5. Open a Pull Request.

## 📄 License

No license has been specified yet. Add a `LICENSE` file if you intend to make the project open source under specific terms.

---

⭐ If you find this project useful, consider giving the repository a star!
