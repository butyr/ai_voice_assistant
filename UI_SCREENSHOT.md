# AI Voice Assistant - Frontend Interface

## Visual Layout

```
┌─────────────────────────────────────────────────────────────────┐
│                    AI Voice Assistant                            │
│                                                                  │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │                                                          │  │
│  │  Chat Messages Area (Scrollable)                        │  │
│  │                                                          │  │
│  │                        ┌──────────────────────┐         │  │
│  │                        │ Hello! How can I     │  ← Bot  │  │
│  │                        │ help you today?      │         │  │
│  │                        └──────────────────────┘         │  │
│  │                                                          │  │
│  │         ┌──────────────────────┐                        │  │
│  │  User → │ What's the weather   │                        │  │
│  │         │ like?                │                        │  │
│  │         └──────────────────────┘                        │  │
│  │                                                          │  │
│  │                        ┌──────────────────────┐         │  │
│  │                        │ I can help you with  │         │  │
│  │                        │ that!                │         │  │
│  │                        └──────────────────────┘         │  │
│  │                                                          │  │
│  └──────────────────────────────────────────────────────────┘  │
│  ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━  │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │ Controls:                                                │  │
│  │  [🔊] [Phi-4 ▼] [US English (Female) ▼] [Microphone ▼] │  │
│  │                                                          │  │
│  │  [🎤] [Type your message...____________] [➤]            │  │
│  └──────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
```

## Interface Components

### 1. **Chat Messages Area**
- **Location**: Top section, takes up most of the interface
- **Styling**: White background with rounded corners and shadow
- **Features**:
  - User messages: Blue background (#3B82F6), white text, right-aligned
  - Bot messages: Gray background (#F3F4F6), dark text, left-aligned
  - Auto-scroll to latest message
  - Loading indicators: Animated bouncing dots (3 dots)

### 2. **Control Panel** (Top row)
- **Audio Toggle Button**
  - Icon: Volume2 (🔊) when enabled, VolumeX (🔇) when muted
  - Circular button with hover effect

- **Model Selector Dropdown**
  - Options:
    - Phi-4
    - DeepSeek R1
    - LLama3.2
    - Nous-Hermes2
  - Default: Phi-4

- **Voice Selector Dropdown**
  - Options:
    - US English (Female)
    - US English (Male)
    - British English (Female)
    - British English (Male)
  - Default: US English (Female)

- **Microphone Device Selector**
  - Lists available audio input devices
  - Auto-selects first available device

### 3. **Input Area** (Bottom row)
- **Microphone Button**
  - Icon: Microphone (🎤)
  - Normal state: Gray background
  - Recording state: Red background (#FEE2E2) with red text
  - Disabled during speech processing

- **Text Input Field**
  - Placeholder: "Type your message..."
  - Enter key to send
  - Disabled during processing
  - Flex-grow to take available space

- **Send Button**
  - Icon: Send arrow (➤)
  - Circular button with hover effect
  - Disabled during processing

## Color Scheme

- **User Messages**: Blue (#3B82F6) with white text
- **Bot Messages**: Light gray (#F3F4F6) with dark text
- **Recording Indicator**: Red (#EF4444)
- **Borders**: Light gray (#E5E7EB)
- **Hover Effects**: Very light gray (#F9FAFB)
- **Background**: White (#FFFFFF)

## Interactions

1. **Voice Input Flow**:
   - Click microphone button → Starts recording (button turns red)
   - Speak your message
   - Click microphone again → Stops recording
   - Shows loading animation while processing speech
   - Transcribed text automatically sent to AI
   - Bot response appears with voice playback

2. **Text Input Flow**:
   - Type message in text field
   - Press Enter or click Send button
   - Bot response streams in real-time
   - Each sentence plays audio simultaneously

3. **Audio Control**:
   - Toggle audio on/off with volume button
   - Stopping current playback when starting new recording
   - Audio queue management for multiple sentences

## Responsive Features

- Maximum width: 2xl (max-w-2xl, approximately 672px)
- Height: 96 units (h-96, approximately 384px)
- Centered on page with margins
- Shadow effect for depth
- Smooth animations for loading states
- Rounded corners throughout

## States

- **Idle**: Ready for input
- **Recording**: Microphone active, button red
- **Processing Speech**: Loading dots shown, controls disabled
- **Bot Typing**: Loading dots in bot message area
- **Playing Audio**: Audio queue active, can be interrupted

## Accessibility

- Hover states on all interactive elements
- Visual feedback for recording state
- Loading indicators for processing states
- Keyboard support (Enter to send)
- Clear visual distinction between user and bot messages
