# claudedesktopqroq

Integration guide for Groq with Claude Desktop.

## Prerequisites
- Groq account & API key
- Groq CLI installed
- Claude Desktop (latest version)
- Internet connection
- Python 3.8+ (optional)

## Steps
1. Verify Groq works from the command line
2. Locate the OpenAI-compatible endpoint for Groq
3. Configure Claude Desktop to use Groq
4. Quick sanity-check inside Claude Desktop
5. Advanced Tweaks (optional)
6. Troubleshooting Cheat-Sheet
7. Keeping Everything Up-to-Date
8. TL;DR – One-Line Summary

## Troubleshooting
- **Invalid API Key**: Re-paste the key, ensure no surrounding quotes/spaces.
- **Model not found**: Run `groq models list` to copy the exact name.
- **Rate limit exceeded**: Add a small delay between messages, or request a higher quota from Groq.
- **No response / blank UI**: Ensure "Streaming" is enabled in the provider config; check firewall/proxy settings.
- **JSON parsing error**: Verify you are on the latest Claude Desktop version; Groq's API is strict about the OpenAI schema.
- **401 Unauthorized**: Ensure the API key is being sent correctly.

## TL;DR
In Claude Desktop Settings → Custom API, set Base URL = https://api.groq.com/openai/v1, API key = your gsk_... key, Model = mixtral-8x7b-32768 (or any Groq model), enable Streaming, save, and start a chat.