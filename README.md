# AI Voice Assistant

A real-time voice-enabled AI assistant with speech-to-text and text-to-speech capabilities. This application provides a conversational interface where users can speak to an AI assistant and receive natural voice responses.

## Features

- **Voice Input**: Speak naturally to the assistant using your microphone
- **Speech Recognition**: Powered by OpenAI's Whisper model for accurate transcription
- **AI Responses**: Intelligent responses generated using Ollama with phi4 model
- **Natural Voice Output**: High-quality text-to-speech using [Kokoro-FastAPI](https://github.com/remsky/Kokoro-FastAPI)
- **Real-time Streaming**: Responses are streamed in real-time for a natural conversation flow
- **Multiple Voice Options**: Choose from different voice profiles (US/UK accents, male/female)
- **Modern UI**: Built with Next.js, React, and Tailwind CSS

## User Interface

![UI Mockup](frontend_mockup.svg)

The interface features a clean, modern chat design with:
- Message bubbles for user (blue) and bot (gray) responses
- Control panel with audio toggle, model selector, voice selector, and microphone device selector
- Input area with microphone button, text field, and send button
- Real-time loading animations

For detailed UI specifications, see [UI_SCREENSHOT.md](UI_SCREENSHOT.md).

## Architecture

The project consists of two main components:

### Backend (FastAPI)
- **API Framework**: FastAPI with CORS support
- **Speech-to-Text**: Whisper large-v3-turbo model
- **Text-to-Speech**: Kokoro TTS via OpenAI-compatible API
- **LLM Integration**: LangChain with Ollama for conversational AI
- **Streaming**: Server-sent events for real-time response delivery

### Frontend (Next.js)
- **Framework**: Next.js 15 with React 19
- **UI Components**: Radix UI and shadcn/ui
- **Styling**: Tailwind CSS
- **Audio Handling**: Web Audio API for recording and playback
- **Real-time Updates**: Event-driven architecture for streaming responses

## Prerequisites

Before running this application, you need to have the following services installed and running:

1. **Ollama**: For running the AI language model
   - Install from [ollama.ai](https://ollama.ai)
   - Pull the phi4 model: `ollama pull phi4:latest`

2. **Kokoro TTS Server**: For text-to-speech conversion
   - Set up [Kokoro-FastAPI](https://github.com/remsky/Kokoro-FastAPI)
   - Should be running on `http://localhost:8880`

3. **FFmpeg**: Required for audio processing
   - Install via your package manager (e.g., `apt-get install ffmpeg`)

4. **Python 3.8+**: For the backend server

5. **Node.js 20+**: For the frontend application

## Installation

### Backend Setup

1. Navigate to the backend directory:
```bash
cd backend
```

2. Install Python dependencies:
```bash
pip install fastapi uvicorn openai whisper langchain langchain-community rich gtts python-multipart
```

3. Ensure Ollama and Kokoro TTS are running

4. Start the backend server:
```bash
python src/main.py
```

The backend will be available at `http://localhost:8000`

### Frontend Setup

1. Navigate to the frontend directory:
```bash
cd frontend
```

2. Install Node.js dependencies:
```bash
npm install
```

3. Start the development server:
```bash
npm run dev
```

4. Open your browser to `http://localhost:3000`

## Usage

1. **Start All Services**: Ensure Ollama, Kokoro TTS, backend, and frontend are all running

2. **Open the Application**: Navigate to `http://localhost:3000` in your browser

3. **Allow Microphone Access**: Grant microphone permissions when prompted

4. **Start Conversation**:
   - Click the microphone button to start recording
   - Speak your question or message
   - Click stop when finished speaking
   - The assistant will transcribe your speech, process it, and respond with voice

5. **Select Voice**: Use the voice selector to choose different voice profiles

6. **Choose Model**: Select different Ollama models if you have others installed

## Project Structure

```
ai_voice_assistant/
├── backend/
│   └── src/
│       ├── main.py          # FastAPI application and endpoints
│       └── assistant.py     # LLM integration with LangChain
├── frontend/
│   ├── src/
│   │   ├── app/            # Next.js app router pages
│   │   ├── components/     # React components
│   │   └── lib/           # Utility functions
│   ├── package.json
│   └── tsconfig.json
├── LICENSE
└── README.md
```

## API Endpoints

### POST `/api/chat`
Stream AI responses with generated audio.

**Request Body:**
```json
{
  "message": "Your text input",
  "voice": "en-US-Standard-A",
  "model": "phi4:latest"
}
```

**Response:** Server-sent events stream with JSON objects containing:
```json
{
  "sentence": "Response text",
  "audioUrl": "data:audio/mp3;base64,..."
}
```

### POST `/api/speech-to-text`
Convert audio to text.

**Request:** Multipart form data with audio file

**Response:**
```json
{
  "text": "Transcribed text"
}
```

## Technology Stack

### Backend
- **FastAPI**: Modern Python web framework
- **Whisper**: OpenAI's speech recognition model
- **LangChain**: Framework for LLM applications
- **Ollama**: Local LLM inference
- **Kokoro TTS**: Neural text-to-speech synthesis

### Frontend
- **Next.js 15**: React framework with App Router
- **React 19**: UI library
- **TypeScript**: Type-safe JavaScript
- **Tailwind CSS**: Utility-first CSS framework
- **shadcn/ui**: High-quality React components
- **Radix UI**: Unstyled, accessible UI primitives

## Configuration

### Backend CORS
The backend is configured to accept requests from `http://localhost:3000`. To change this, modify the CORS settings in `backend/src/main.py`:

```python
app.add_middleware(
    CORSMiddleware,
    allow_origins=["http://localhost:3000"],  # Update this
    ...
)
```

### Voice Options
Available voices can be configured in `backend/src/main.py` in the `voice_map` dictionary.

### LLM Model
Change the default model by modifying the `model` parameter in requests or updating the default in `backend/src/main.py`.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Acknowledgments

- [Kokoro-FastAPI](https://github.com/remsky/Kokoro-FastAPI) for the TTS service
- [Ollama](https://ollama.ai) for local LLM inference
- [OpenAI Whisper](https://github.com/openai/whisper) for speech recognition
- [LangChain](https://github.com/langchain-ai/langchain) for LLM integration

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## Support

For issues and questions, please open an issue on the GitHub repository.
