# Solver for Sparx

A Chrome extension (Manifest V3) that reads Sparx Maths, Sparx Reader and Sparx Science questions and explains how to solve them with an AI model.

## Features

- Reads the question from the page, including pictures.
- Shows a step-by-step explanation in a side panel.
- Supports Gemini, Groq, OpenRouter and Anthropic.
- Works with free API keys. No paid plan is needed.
- Keeps your API key in Chrome local storage.

## Solver options

Open the solver panel to change these options. They are saved in Chrome.

- **Fallback** (on by default): if the model fails during Auto-fill, the extension starts Auto-fill again. The wait grows after each failure, up to 30 seconds, and it keeps trying until the model answers, you press Stop, or the error is permanent. It does not retry a missing or invalid API key, a spent daily limit, or a privacy block. Each retry sends the question and images to the model again.
- **Max out SRP** (Sparx Reader only, off by default): starts Auto-fill when a reading section or question appears and skips the extension's reading-time wait. Sparx can still apply its own reading check. If Sparx says you read too fast, read for longer.

## Install

1. Download or clone this repo.
2. Open `chrome://extensions`.
3. Turn on **Developer mode**.
4. Click **Load unpacked** and select this folder. A ready-to-load zip is in `dist/`.
5. Open the extension, pick a provider, and paste an API key.

## Free API keys

| Provider | Where to get a key | Notes |
| --- | --- | --- |
| Google Gemini | https://aistudio.google.com/apikey | Free tier |
| Groq | https://console.groq.com/keys | Free tier, text only |
| OpenRouter | https://openrouter.ai/keys | Free models need no credits |
| Anthropic | https://platform.claude.com | Paid |

OpenRouter models in the extension:

- Nemotron Super VL (free, reads images)
- Gemma 4 31B (free, reads images)
- Muse Ember 1.1 (free, fast, reads images)

Free models have daily limits. OpenRouter gives 50 free requests a day, or 1,000 if you have bought $10 or more in total. A negative balance blocks free models.

OpenRouter uses only the model you pick in the extension popup. It does not switch to another model. If that model returns a busy error (502 or 503), an empty reply, an unreadable reply, or a refusal on Sparx Reader, the extension waits a few seconds and asks the same model again, up to 3 times, including when the model is busy (429). It stops at once on permanent errors, such as a bad key, no credits, a daily limit, a privacy block, or a missing model. If OpenRouter says it has no free endpoint for your key, open OpenRouter Settings → Privacy and allow free endpoints.

## Privacy

- Your API key is stored in Chrome storage. It is sent only to the provider you pick.
- Questions and images go to that provider so it can answer.
- The extension sends a random install ID, its version, the model family, and daily question counts to the project's stats endpoint.
- Pro mode uses a hosted service. The free key modes call the provider directly.

## Notes

- This project is not affiliated with Sparx Learning.
- Use it at your own risk. Follow your school's rules.
- Bundled libraries and their licenses are listed in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

## License

MIT. See [LICENSE](LICENSE).
