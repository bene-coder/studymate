# Architecture

StudyMate is a single-page web app with no backend of its own. The browser runs the speech, sentiment and storage steps, and calls the Gemini API directly for replies.

## Main parts

| Part | File | Responsibility |
|---|---|---|
| App shell | `src/App.jsx` | Connects input, workers, fusion, replies and storage |
| Sentiment worker | `src/emotionWorker.js` | Runs the sentiment model away from the main thread |
| Audio worker | `src/audioWorker.js` | Runs Whisper, loaded on the first microphone tap |
| Recorder | `src/hooks/useAudioRecorder.js` | Captures microphone audio at 16 kHz |
| Voice features | `src/audio/mfccExtractor.js` | Turns a recording into one score from -1 to 1 |
| Coordinator | `src/fusion/fusionCoordinator.js` | Waits for the text and voice results |
| Fusion | `src/fusion/fusionLayer.js` | Combines both signals into a learning state |
| Strategy | `src/fusion/responseStrategy.js` | Maps the state to tone, support and pacing |
| Replies | `src/ai/` | Builds the prompt and streams the Gemini reply |
| Storage | `src/db/` | Saves sessions and messages, exports CSV |

Paths are relative to `study-companion/`.

## A voice question, step by step

```mermaid
sequenceDiagram
    actor Student
    participant App
    participant Audio as Audio worker
    participant Sentiment as Sentiment worker
    participant Gemini as Gemini API
    Student->>App: Records a question
    App->>App: Scores voice features
    App->>Audio: Sends the recording
    Audio-->>App: Returns the transcript
    App->>Sentiment: Sends the transcript
    Sentiment-->>App: Returns sentiment and confidence
    App->>App: Combines signals and picks a strategy
    App->>Gemini: Sends question, history and instructions
    Gemini-->>App: Streams the reply
    App-->>Student: Shows the reply
```

A typed question skips the audio steps and uses a neutral voice score of 0.

## Combining the signals

```text
score = 0.65 × text sentiment + 0.35 × voice score
```

The 65/35 split is a design choice, not a measured optimum. The rules run in this order:

| Order | Condition | State |
|---|---|---|
| 1 | Negative text, and either a voice score above 0.15 or a combined score below -0.30 | Frustrated |
| 2 | Four words or fewer, and not negative | Bored |
| 3 | Combined score of 0.15 or more | Engaged |
| 4 | Combined score from -0.05 up to 0.15 | Bored |
| 5 | Anything else | Confused |

These states guide teaching style. They are not a psychological assessment.

**Known weaknesses:** neutral typed text always lands in rule 2 or 4, so ordinary questions are treated as boredom. Voice messages reach rule 2 with no text, so every voice message that is not negative is also treated as boredom. See the [roadmap](roadmap.md).

## Data and privacy

| Data | Where it goes |
|---|---|
| Voice recording | Processed on the device and not saved by the app |
| Sessions, messages and detected states | Stored in the browser's IndexedDB |
| Question, recent messages and teaching instructions | Sent to the Google Gemini API |
| CSV export | Saved to the device when the student chooses to export |

## Model downloads

| Model | Loaded | Size |
|---|---|---|
| Sentiment (`model_q4.onnx`) | When the app opens | About 99 MB |
| Whisper Tiny English | On the first microphone tap | About 150 MB, according to notes in the code |

After the first download the browser can reuse cached copies. Replies always need an internet connection, so StudyMate is not fully offline.

## Hosting

Vercel builds and serves the app. `vercel.json` sets the cross-origin isolation headers (COEP and COOP) that browsers require for multi-threaded WebAssembly. Any backend or resource from another site must be compatible with them.

## Planned change

A small backend will hold the Gemini key and make requests for the app. The key must move there before StudyMate is opened to the public.
