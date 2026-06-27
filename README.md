# 🤖 AskMeAnyThing AI — Backend

A **Spring Boot** backend that exposes a conversational AI REST API powered by **OpenAI GPT models** via **Spring AI 2.0**. Users can ask any question and receive intelligent, context-aware answers in real time.

> ⚠️ **Status: Work In Progress** — The project is fully scaffolded with all dependencies and architecture in place. `ChatClientConfig` and `ChatController` implementations are currently under active development.

---

## 📌 Table of Contents

- [Overview](#-overview)
- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [Architecture](#-architecture)
- [Project Structure](#-project-structure)
- [Prerequisites](#-prerequisites)
- [Getting Started](#-getting-started)
- [Configuration](#-configuration)
- [API Endpoints](#-api-endpoints)
- [Request & Response Examples](#-request--response-examples)
- [How Spring AI Works](#-how-spring-ai-works)
- [Frontend Integration](#-frontend-integration)
- [Author](#-author)

---

## 📖 Overview

**AskMeAnyThing AI Backend** is a lightweight REST API service that acts as a bridge between a frontend chat interface and OpenAI's GPT models. Built with **Spring AI 2.0**, it abstracts away the complexity of prompt building, model configuration, and HTTP communication with OpenAI — letting you focus on building a great conversational experience.

The core idea is simple:
- User sends a question via REST API
- Backend forwards it to OpenAI via Spring AI's `ChatClient`
- OpenAI responds with an intelligent answer
- Backend returns the answer to the client

---

## ✨ Features

- 💬 Ask any question and get AI-generated answers via OpenAI GPT
- ⚡ Streaming and non-streaming response support (via Spring AI)
- 🔧 Clean `ChatClient` abstraction — no raw OpenAI SDK boilerplate
- 🌐 RESTful API with Spring MVC
- 🛠 Simple, minimal setup — just add your OpenAI API key and run
- 🔌 Ready for frontend integration (React, Angular, mobile apps)

---

## 🛠 Tech Stack

| Layer           | Technology                                      |
|-----------------|-------------------------------------------------|
| Language        | Java 21                                         |
| Framework       | Spring Boot 4.1                                 |
| AI Integration  | Spring AI 2.0 (`spring-ai-starter-model-openai`)|
| AI Model        | OpenAI GPT (GPT-4o / GPT-4 / GPT-3.5-turbo)    |
| Web             | Spring MVC (`spring-boot-starter-webmvc`)       |
| Build Tool      | Maven                                           |

---

## 🏗 Architecture

```
Client (Browser / Mobile / Postman)
              │
              │  HTTP Request: "What is black hole?"
              ▼
   ┌──────────────────────┐
   │    ChatController     │   REST layer — /api/chat/**
   │  (Spring MVC)         │
   └──────────┬───────────┘
              │
   ┌──────────▼───────────┐
   │  ChatClientConfig     │   Spring AI configuration
   │                       │   Builds & exposes ChatClient bean
   │                       │   • Model selection (GPT-4o etc.)
   │                       │   • System prompt / persona setup
   │                       │   • Temperature, max-tokens, etc.
   └──────────┬───────────┘
              │
   ┌──────────▼───────────┐
   │   Spring AI           │   Abstraction layer
   │   ChatClient          │   Handles prompt building,
   │                       │   OpenAI API calls, response parsing
   └──────────┬───────────┘
              │  HTTPS
              ▼
   ┌──────────────────────┐
   │   OpenAI API          │   api.openai.com/v1/chat/completions
   │   GPT-4o / GPT-4 /   │
   │   GPT-3.5-turbo       │
   └──────────────────────┘
```

---

## 📁 Project Structure

```
AskMeAnyThingAi_Backend/
├── pom.xml
└── src/
    ├── main/
    │   ├── java/com/cfs/askmeanythingai/
    │   │   ├── AskMeAnyThingAiApplication.java   # Spring Boot entry point (@SpringBootApplication)
    │   │   ├── config/
    │   │   │   └── ChatClientConfig.java          # Configures Spring AI ChatClient bean
    │   │   │                                      # (model, system prompt, options)
    │   │   └── controller/
    │   │       └── ChatController.java            # REST endpoints for chat/Q&A
    │   └── resources/
    │       └── application.properties             # App config (OpenAI key, model, options)
    └── test/
        └── java/com/cfs/askmeanythingai/
            └── AskMeAnyThingAiApplicationTests.java  # Context load test
```

---

## 📋 Prerequisites

- **Java 21+** — [Download](https://adoptium.net/)
- **Maven 3.8+** — [Download](https://maven.apache.org/)
- **OpenAI API Key** — [Get yours at platform.openai.com](https://platform.openai.com/api-keys)

---

## 🚀 Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/mohitpawar61/AskMeAnyThingAi_Backend.git
cd AskMeAnyThingAi_Backend
```

### 2. Add Your OpenAI API Key

Edit `src/main/resources/application.properties`:

```properties
spring.application.name=AskMeAnyThingAi

# OpenAI Configuration
spring.ai.openai.api-key=sk-your-openai-api-key-here
spring.ai.openai.chat.options.model=gpt-4o
spring.ai.openai.chat.options.temperature=0.7
spring.ai.openai.chat.options.max-tokens=1000
```

> ⚠️ **Never commit your API key to Git.** Use environment variables or a `.env` file in production.

### 3. Build and Run

```bash
mvn clean install
mvn spring-boot:run
```

The application starts at: **`http://localhost:8080`**

---

## 🔧 Configuration

### `application.properties` — Full Reference

```properties
spring.application.name=AskMeAnyThingAi

# ─── OpenAI API ─────────────────────────────────────────────
spring.ai.openai.api-key=sk-your-openai-api-key-here

# Model to use (gpt-4o | gpt-4 | gpt-3.5-turbo)
spring.ai.openai.chat.options.model=gpt-4o

# Response creativity — 0.0 (deterministic) to 1.0 (creative)
spring.ai.openai.chat.options.temperature=0.7

# Maximum tokens in the AI's response
spring.ai.openai.chat.options.max-tokens=1000

# ─── Server ─────────────────────────────────────────────────
server.port=8080
```

### Using Environment Variables (Recommended for Production)

Instead of hardcoding the API key, export it as an environment variable:

```bash
export SPRING_AI_OPENAI_API_KEY=sk-your-openai-api-key-here
mvn spring-boot:run
```

Or pass it at runtime:

```bash
java -jar target/AskMeAnyThingAi-0.0.1-SNAPSHOT.jar \
  --spring.ai.openai.api-key=sk-your-key-here
```

### `ChatClientConfig` — What It Does

The `ChatClientConfig` class is a `@Configuration` bean that builds and exposes the Spring AI `ChatClient`. It typically:

```java
@Configuration
public class ChatClientConfig {

    @Bean
    public ChatClient chatClient(ChatClient.Builder builder) {
        return builder
            .defaultSystem("You are a helpful assistant. Answer clearly and concisely.")
            .build();
    }
}
```

You can customize:
- **System prompt** — sets the AI's persona and behaviour
- **Default options** — model, temperature, max tokens
- **Advisors** — add memory, logging, or RAG (Retrieval-Augmented Generation) advisors

---

## 📡 API Endpoints

### Chat

| Method | Endpoint         | Description                                    | Auth Required |
|--------|------------------|------------------------------------------------|---------------|
| POST   | `/api/chat/ask`  | Send a question, receive an AI-generated answer| No            |
| GET    | `/api/chat/ask`  | Ask via query param (simple GET interface)     | No            |

---

## 📝 Request & Response Examples

### POST — Ask a Question

```http
POST /api/chat/ask
Content-Type: application/json

{
  "question": "What is a black hole?"
}
```

**Response:**
```json
{
  "answer": "A black hole is a region of spacetime where gravity is so strong that nothing — not even light or other electromagnetic waves — has enough speed to escape it. Black holes form when massive stars collapse at the end of their life cycle..."
}
```

---

### GET — Simple Query Parameter Interface

```http
GET /api/chat/ask?question=What+is+machine+learning
```

**Response:**
```json
{
  "answer": "Machine learning is a subset of artificial intelligence that enables systems to learn and improve from experience without being explicitly programmed. It focuses on developing algorithms that can access data and use it to learn for themselves..."
}
```

---

### Streaming Response (Optional)

Spring AI supports streaming responses using `Flux<String>` for token-by-token delivery:

```http
GET /api/chat/stream?question=Explain+quantum+computing
Accept: text/event-stream
```

**Response (Server-Sent Events):**
```
data: Quantum

data:  computing

data:  is a type

data:  of computation...
```

---

## 🧠 How Spring AI Works

Spring AI 2.0 abstracts OpenAI integration into a clean, fluent API:

```
Your Code                Spring AI                   OpenAI
──────────               ─────────                   ──────
chatClient               ChatClient                  api.openai.com
  .prompt()         →    Builds prompt object    →   POST /v1/chat/completions
  .user(question)        Serializes to JSON
  .call()           ←    Parses JSON response    ←   { choices: [...] }
  .content()             Returns plain String
```

### Typical Controller Implementation

```java
@RestController
@RequestMapping("/api/chat")
public class ChatController {

    private final ChatClient chatClient;

    public ChatController(ChatClient chatClient) {
        this.chatClient = chatClient;
    }

    @PostMapping("/ask")
    public Map<String, String> ask(@RequestBody Map<String, String> body) {
        String question = body.get("question");
        String answer = chatClient
            .prompt()
            .user(question)
            .call()
            .content();
        return Map.of("answer", answer);
    }

    @GetMapping("/ask")
    public Map<String, String> askGet(@RequestParam String question) {
        String answer = chatClient
            .prompt()
            .user(question)
            .call()
            .content();
        return Map.of("answer", answer);
    }
}
```

### Streaming Implementation

```java
@GetMapping(value = "/stream", produces = MediaType.TEXT_EVENT_STREAM_VALUE)
public Flux<String> stream(@RequestParam String question) {
    return chatClient
        .prompt()
        .user(question)
        .stream()
        .content();
}
```

---

## 🔌 Frontend Integration

### JavaScript (Fetch API)

```javascript
// POST — Ask a question
async function askQuestion(question) {
  const response = await fetch('http://localhost:8080/api/chat/ask', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ question })
  });
  const data = await response.json();
  console.log(data.answer);
}

askQuestion("What is artificial intelligence?");
```

### JavaScript — Streaming (EventSource)

```javascript
const question = encodeURIComponent("Explain neural networks");
const source = new EventSource(
  `http://localhost:8080/api/chat/stream?question=${question}`
);

source.onmessage = (event) => {
  process.stdout.write(event.data); // prints token-by-token
};

source.onerror = () => source.close();
```

### cURL Examples

```bash
# POST request
curl -X POST http://localhost:8080/api/chat/ask \
  -H "Content-Type: application/json" \
  -d '{"question": "What is the speed of light?"}'

# GET request
curl "http://localhost:8080/api/chat/ask?question=What+is+DNA"
```

### CORS Configuration (for frontend apps)

If your frontend runs on a different port (e.g. React on `localhost:3000`), add CORS config:

```java
@Configuration
public class CorsConfig implements WebMvcConfigurer {
    @Override
    public void addCorsMappings(CorsRegistry registry) {
        registry.addMapping("/api/**")
            .allowedOrigins("http://localhost:3000")
            .allowedMethods("GET", "POST");
    }
}
```

---

## 🤖 Supported OpenAI Models

| Model           | Best For                                    | Cost  |
|-----------------|---------------------------------------------|-------|
| `gpt-4o`        | Best quality, fast, multimodal              | $$    |
| `gpt-4`         | High accuracy, complex reasoning            | $$$   |
| `gpt-4-turbo`   | High accuracy + large context window (128k) | $$$   |
| `gpt-3.5-turbo` | Fast, affordable, good for simple Q&A       | $     |

Change the model in `application.properties`:
```properties
spring.ai.openai.chat.options.model=gpt-4o
```

---

## 👨‍💻 Author

**Mohit Pawar**
- GitHub: [@mohitpawar61](https://github.com/mohitpawar61)

---

## 📄 License

This project is for educational and development purposes.
