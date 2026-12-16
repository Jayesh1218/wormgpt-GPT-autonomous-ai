
# 🐛 WormAI Studio

### Advanced Autonomous Multimodal AI Assistant for Android

WormAI Studio is a powerful Android AI assistant built using Kotlin, Jetpack Compose and Material 3. It combines multiple AI providers, autonomous AI agents, voice interaction, coding tools, project management and intelligent automation in one application.

## 🚀 Core Features

### 1. Multi-Model AI System
- OpenAI GPT integration
- Google Gemini integration
- Anthropic Claude integration
- DeepSeek AI integration
- xAI Grok integration
- Intelligent model selection
- Automatic provider fallback
- Streaming AI responses
- Multimodal image and document support

### 2. Autonomous AI Agent System
- MasterAgent orchestration
- Specialist agent management
- Automatic task planning
- Agent-to-agent task delegation
- Multi-step task execution
- Failure detection and retry
- Execution progress tracking
- Final task reports

### 3. AI Voice Assistant
- English voice commands
- Hindi voice commands
- Marathi voice commands
- Speech recognition
- Text-to-speech responses
- Interactive animated voice interface

### 4. AI Coding Workspace
- Code generation
- Code modification
- Error detection
- Debugging assistance
- Python execution through backend
- Terminal-style output
- Project source management

### 5. Android APK Development
- Android project workspace
- APK build backend integration
- Build status tracking
- Build logs
- APK download URL support
- Project ZIP support

### 6. AI Document Assistant
- PDF text extraction
- DOCX text extraction
- Document analysis
- AI document summarization
- Image attachments
- Chat document support

### 7. Task Center
- Create and manage tasks
- Task execution progress
- Background scheduling
- WorkManager integration
- Completion notifications
- Task status management

### 8. Project Workspace
- Create projects
- Project file lists
- Room database storage
- Project organization
- Project execution workspace

### 9. GitHub Integration
- GitHub Personal Access Token
- Repository listing
- Issue creation
- Repository automation

### 10. Security and Privacy
- Encrypted API key storage
- EncryptedSharedPreferences
- Database backup
- Database restore
- Local data protection

## 🏗️ Technology Stack

| Technology | Purpose |
|---|---|
| Kotlin | Android development |
| Jetpack Compose | Modern UI |
| Material 3 | UI components |
| Room Database | Local storage |
| WorkManager | Background tasks |
| Retrofit / API clients | Network communication |
| Kotlin Coroutines | Asynchronous operations |
| SSE | Streaming responses |
| EncryptedSharedPreferences | Secure key storage |
| FastAPI | Optional backend |

## 🧠 AI Providers

| Provider | Model |
|---|---|
| OpenAI | GPT-4o mini |
| Google | Gemini 2.5 Flash |
| Anthropic | Claude 3.5 Sonnet |
| DeepSeek | DeepSeek Reasoner |
| xAI | Grok 4 |

Models require user-provided API keys.

## 📂 Project Architecture

```text
WormAI/
├── app/
│   └── src/main/java/com/wormai/app/
│       ├── WormAIApp.kt
│       ├── MainActivity.kt
│       ├── di/
│       │   └── ServiceLocator.kt
│       ├── data/
│       │   ├── db/
│       │   └── repository/
│       ├── network/
│       │   ├── LlmClient.kt
│       │   ├── LlmApis.kt
│       │   ├── LlmDtos.kt
│       │   ├── GithubClient.kt
│       │   └── ExecutionClient.kt
│       ├── domain/
│       │   ├── MasterAgent.kt
│       │   └── SpecialistRegistry.kt
│       ├── voice/
│       │   └── VoiceController.kt
│       ├── work/
│       │   └── TaskWorker.kt
│       ├── util/
│       └── ui/
├── backend/
├── gradle/
├── build.gradle.kts
├── settings.gradle.kts
└── README.md
```

## ⚙️ Installation

Requirements:

- Android Studio Ladybug or newer
- JDK 17
- Android SDK
- Android API 26+
- Gradle 8.9

Clone the repository:

```bash
git clone https://github.com/jayeshmore9007-alt/wormgpt-.git

cd wormgpt-
```

Build debug APK:

```bash
./gradlew assembleDebug
```

APK output:

```text
app/build/outputs/apk/debug/app-debug.apk
```

## 🔑 API Configuration

Open the application Settings and configure your API keys.

Supported providers:

- OpenAI API Key
- Gemini API Key
- Anthropic API Key
- DeepSeek API Key
- xAI API Key
- GitHub Personal Access Token

API keys are stored locally using encrypted preferences.

## 🌐 Backend API

Optional backend endpoints:

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/v1/health` | Health check |
| POST | `/api/v1/execute/code` | Code execution |
| POST | `/api/v1/execute/browser` | Browser automation |
| POST | `/api/v1/build/apk` | Android APK build |
| POST | `/api/v1/extract/text` | Document extraction |

Default emulator backend:

```text
http://10.0.2.2:8080/
```

Configure your deployed backend URL in application Settings.

## 🔄 AI Agent Workflow

```text
User Goal
    |
    v
MasterAgent
    |
    v
Task Planning
    |
    v
Specialist Agent Selection
    |
    v
Task Execution
    |
    v
Tool Integration
    |
    v
Error Detection
    |
    v
Retry if Required
    |
    v
Final Result
    |
    v
Task Center
```

## 🛡️ Security

- No hardcoded API keys
- Encrypted local key storage
- User-controlled API configuration
- Database backup and restore
- Bounded backend execution timeouts
- Backend authentication should be configured before public deployment

## 📱 Platform

- Android
- Kotlin
- Jetpack Compose
- Material Design 3

## 👨‍💻 Developer

**WormAI Studio**

GitHub: https://github.com/jayeshmore9007-alt

Repository: https://github.com/jayeshmore9007-alt/wormgpt-

## 📌 Development Status

WormAI Studio is an evolving Android AI assistant project.

Feature descriptions represent the project design and integration targets. Actual functionality depends on implementation, configured API keys and backend availability.

## 📜 License

Add your preferred open-source license before distributing the project.
