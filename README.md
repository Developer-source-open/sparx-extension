# Solver for Sparx

A Chrome extension (Manifest V3) that reads Sparx Maths, Sparx Reader and Sparx Science questions and explains how to solve them with an AI model.

## Features

- Reads the question from the page, including pictures.
- Shows a step-by-step explanation in a side panel.
- Supports Gemini, Groq, OpenRouter and Anthropic.
- Works with free API keys. No paid plan is needed.
- Keeps your API key in Chrome local storage.

## Install

1. Download or clone this repo.
2. Open `chrome://extensions`.
3. Turn on **Developer mode**.
4. Click **Load unpacked** and select this folder.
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
