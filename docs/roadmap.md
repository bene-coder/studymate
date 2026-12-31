# Roadmap and known issues

Work is grouped by stage. Voice and sentiment detection stay at the centre of the project.

## Stage 1: Safe and correct

| # | Problem | Where | Done when |
|---|---|---|---|
| 1 | The Gemini key is included in the public JavaScript | `src/ai/responseGenerator.js` | A backend holds a new key, and the build contains none |
| 2 | Replies that take over 25 seconds trigger two more AI requests | `src/App.jsx`, `src/fusion/fusionCoordinator.js` | One question makes one request |
| 3 | A message sent while the sentiment model loads can be answered twice | Same files | One question gets one reply |
| 4 | A recording with no speech sends old or empty input to the AI | `src/App.jsx` | Nothing is sent, and the student is asked to try again |
| 5 | Neutral typed questions, and all voice messages that are not negative, are treated as boredom. Browser check F01 fails for the same reason | `src/fusion/fusionLayer.js`, `src/App.jsx` | Ordinary questions get a neutral teaching style, voice messages can reach every state, and F01 passes |
| 6 | Denying the microphone locks the input until refresh | `src/App.jsx` | The student can keep typing |
| 7 | After a refresh the AI loses the conversation, and the session can be renamed | `src/App.jsx` | History and title survive a refresh |
| 8 | A failed sentiment model download shows "Loading models" forever | `src/App.jsx` | The student sees an error and can retry |
| 9 | Dependencies have known vulnerabilities (24 reported on 31 December 2026) | `package.json` | No high or critical findings remain, or each is explained |

## Stage 2: Complete the experience

| # | Problem | Where |
|---|---|---|
| 10 | The study topic prompt never appears | `src/components/ChatView.jsx` |
| 11 | Every student is shown the same fixed name | `src/App.jsx` |
| 12 | The app icons named in the manifest do not exist | `public/icons/` |
| 13 | CSV export leaves out topic and session length | `src/db/exportCSV.js` |
| 14 | "Ready to use offline" is misleading, because replies need internet | `src/components/Sidebar.jsx` |
| 15 | The 28 browser checks cannot run automatically | `public/test-runner.html` |
| 16 | The voice scorer ignores the 16 kHz sample rate it is given | `src/audio/mfccExtractor.js` |
| 17 | The first visit downloads about 99 MB | `src/emotionWorker.js` |

## Stage 3: Proposed next feature

**Spoken understanding check.** The student explains a topic aloud. StudyMate checks whether the explanation is right and how sure the student sounds, then decides whether to move on, reinforce or re-teach.

This needs reliable transcription of Nigerian accents and a way to measure how often the confidence estimate is right.

## Infrastructure

Continuous integration, branch protection, containers, deployment environments and monitoring are tracked separately as DevOps work.
