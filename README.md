# Apollo Assist — Voice AI Agent

A real-time voice AI assistant for Apollo Hospitals built with **React**, **TypeScript**, **Vite**, and the **Google Gemini Live API** (`@google/genai`). It supports spoken-word consultations, real-time audio visualization, and function calling for common hospital workflows.

## Features

- **Real-Time Voice Interaction:** Bidirectional PCM audio streaming (16 kHz input, 24 kHz output) using the Web Audio API and Gemini Live (`gemini-2.5-flash-native-audio-preview-09-2025`).
- **Live Audio Visualizer:** Canvas-based waveform display synced to the assistant's output audio.
- **Tool / Function Calling:**
  - `checkAvailability` — Search doctors by name or specialty (with optional location filter).
  - `bookAppointment` — Confirm and create a mock appointment booking ID.
  - `checkAppointmentStatus` — Look up existing mock appointments by booking ID.
  - `cancelAppointment` — Cancel an appointment by booking ID.
  - `rescheduleAppointment` — Reschedule an appointment to a new date/time.
  - `checkBill` — Retrieve invoice amounts and breakdowns by invoice ID.
- **Mute & Interrupt Handling:** Mute toggle for the microphone and playback queue reset when the user interrupts the assistant.

## Project Structure

```text
Apollo-voice-agent/
├── components/
│   ├── AudioVisualizer.tsx   # Canvas waveform visualizer
│   ├── Header.tsx            # Top navigation header
│   └── VoiceAgent.tsx        # Core Gemini Live session, audio I/O, and tool handlers
├── utils/
│   └── audioUtils.ts         # Base64 conversion, 16 kHz resampling, and PCM decoding
├── App.tsx                   # Root layout
├── constants.ts              # System prompt, mock data, model config, and tool schemas
├── types.ts                  # Shared TypeScript interfaces and enums
├── index.html
├── index.tsx
├── vite.config.ts
└── package.json
```

## Getting Started

### Prerequisites

- Node.js (v18+ recommended)
- A Google Gemini API key

### Setup

1. Install dependencies:
   ```bash
   npm install
   ```
2. Create a `.env.local` file in the project root with your Gemini API key:
   ```env
   GEMINI_API_KEY=your_gemini_api_key_here
   ```
3. Start the development server:
   ```bash
   npm run dev
   ```
4. Build for production:
   ```bash
   npm run build
   ```

## Tech Stack

- **Frontend:** React 19, TypeScript 5.8, Lucide Icons
- **Build Tool:** Vite 6
- **AI SDK:** `@google/genai` (Gemini Live API)

## Notes

- Doctor availability, appointments, and invoices in `constants.ts` are **mock data** for demonstration purposes.
- `vite.config.ts` injects `GEMINI_API_KEY` into the client bundle for local/demo use. Avoid deploying with a privileged API key exposed client-side.
