# Sentiment model

StudyMate labels each message **positive**, **neutral** or **negative**.

## Where it comes from

| | |
|---|---|
| Published copy | [Shrewdd/studymate-sentiment](https://huggingface.co/Shrewdd/studymate-sentiment) |
| Original model | [Davlan/naija-twitter-sentiment-afriberta-large](https://huggingface.co/Davlan/naija-twitter-sentiment-afriberta-large) |
| Base model | [castorini/afriberta_large](https://huggingface.co/castorini/afriberta_large) |
| Training data | [NaijaSenti](https://github.com/hausanlp/NaijaSenti): tweets in Hausa, Igbo, Nigerian Pidgin and Yoruba |
| Changes for StudyMate | Converted to ONNX and compressed to 4-bit so it can run in a browser |

The final classification layer of the ONNX export was compared with the original on 31 December 2026 and is byte-for-byte identical. The model in use is therefore a converted copy, not a retrained one.

## Reported accuracy

The original authors report these test scores. They were measured on tweets, before compression.

| Language | F1 score |
|---|---|
| Hausa | 81.2 |
| Igbo | 80.8 |
| Nigerian Pidgin | 74.5 |
| Yoruba | 80.4 |

## Limits

- **Tweets are not study questions.** The authors warn that the model may not work as well in other settings.
- **English is not a listed training language.** Many StudyMate messages are in English.
- **The compressed version has not been measured.** Its accuracy may differ from the scores above.
- **Sentiment is not a learning state.** "Bored" and "confused" come from StudyMate's own rules, not from the model.

## Licence

The original model's page does not state a licence. The [NaijaSenti dataset page](https://huggingface.co/datasets/HausaNLP/NaijaSenti-Twitter) lists CC BY-NC-SA 4.0, which does not allow commercial use.
