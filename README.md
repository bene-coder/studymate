# StudyMate

StudyMate is an AI study companion for Nigerian university students. Students ask questions by typing or speaking, and StudyMate adapts how it explains a topic to how the student seems to be feeling: frustrated, confused, bored or engaged.

> **Status:** working prototype, under active improvement. It is not ready for public use. The Gemini API key is currently exposed in the browser build, so there is no public demo. See the [roadmap](docs/roadmap.md).

## Why it exists

Most AI assistants respond only to the words in a question. StudyMate also looks at the sentiment of the message and, for voice, the sound of the recording. It is designed around Nigerian English and Pidgin, code-switching, and modest phones.

## What it does

- **Text and voice input.** Speech is transcribed on the student's device.
- **Sentiment detection.** An African-language sentiment model runs in the browser.
- **Voice analysis.** Basic acoustic features add a second signal to spoken questions.
- **Adaptive replies.** The detected state changes the tone, pace and level of support in the prompt sent to Gemini.
- **Saved sessions.** Conversations are stored in the browser and can be exported as CSV.
- **Light and dark themes** on desktop and mobile.

## How it works

```mermaid
flowchart LR
    T["Typed question"] --> S["Sentiment model"]
    V["Spoken question"] --> W["Whisper transcription"]
    V --> A["Voice features"]
    W --> S
    S --> F["Fusion: 65% text, 35% voice"]
    A --> F
    F --> R["Teaching strategy"]
    R --> G["Gemini API"]
    G --> C["Streamed reply"]
```

Everything before the Gemini API runs on the student's device. The question and recent conversation are then sent to Google to generate the reply. [Architecture](docs/architecture.md) covers this in detail.

## Tech stack

| Area | Technology |
|---|---|
| Interface | React 19, Vite 8, Tailwind CSS 4 |
| On-device AI | Transformers.js, Whisper Tiny (English), AfriBERTa sentiment model |
| Voice features | Meyda |
| Replies | Google Gemini API |
| Storage | IndexedDB through Dexie |
| Hosting | Vercel |

## Getting started

You need [Node.js](https://nodejs.org/) 22.13 or later, and a [Gemini API key](https://aistudio.google.com/apikey).

```bash
git clone https://github.com/bene-coder/studymate.git
cd studymate/study-companion
npm ci
cp .env.example .env
```

Add your key to `.env`. On `localhost` the app loads the sentiment model from disk, and that file is too large for Git, so download it once:

```bash
mkdir -p public/models/sentiment/onnx
curl -L -o public/models/sentiment/onnx/model_q4.onnx \
  https://huggingface.co/Shrewdd/studymate-sentiment/resolve/main/onnx/model_q4.onnx
```

Then start the app and open <http://localhost:5173>:

```bash
npm run dev
```

The sentiment model is about 99 MB. The voice model downloads separately the first time you tap the microphone.

> **Do not publish a build made with your key.** Vite places it in the public JavaScript.

## Testing

```bash
npm run lint
npm run build
```

With the app running, open <http://localhost:5173/test-runner.html> for 28 browser checks covering fusion, teaching strategies, storage, export and the app shell. On 31 December 2026, 27 passed and one failed (F01, "Positive text → Engaged state"). The cause is item 5 on the [roadmap](docs/roadmap.md). Moving these to an automated test command is on the roadmap.

## Project structure

```text
studymate/
├── docs/                 Architecture, model notes and roadmap
├── .github/              Pull request and issue templates
└── study-companion/      The web app
    ├── public/           Static files, model settings, browser test page
    └── src/
        ├── ai/           Prompts and Gemini requests
        ├── audio/        Voice feature extraction
        ├── components/   Interface
        ├── db/           Local storage and CSV export
        ├── fusion/       Combining signals and choosing a strategy
        └── hooks/        Recording and theme
```

## Documentation

- [Architecture](docs/architecture.md)
- [Sentiment model](docs/sentiment-model.md)
- [Roadmap and known issues](docs/roadmap.md)
- [Contributing](CONTRIBUTING.md)

## Acknowledgements

- [naija-twitter-sentiment-afriberta-large](https://huggingface.co/Davlan/naija-twitter-sentiment-afriberta-large), the sentiment model StudyMate uses in compressed form
- [NaijaSenti](https://github.com/hausanlp/NaijaSenti), the dataset behind that model
- [Whisper](https://github.com/openai/whisper) and [Transformers.js](https://github.com/huggingface/transformers.js)

## Author

Built and maintained by [Onyiriagha Benedictus](https://github.com/bene-coder).
