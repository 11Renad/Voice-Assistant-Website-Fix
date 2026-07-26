# Renad — Voice Chatbot (Gemini)

Arabic voice chatbot using Google Gemini and the Web Speech API.

## Project Structure

```
renad/
├── .htaccess        # Blocks direct access to config.php
├── index.html       # Frontend UI
├── style.css        # Styles
├── app.js           # Speech recognition, TTS, calls api/chat.php
├── config.php       # Gemini API key (set yours here)
├── api/
│   └── chat.php     # Backend proxy calling Gemini API
└── README.md
```

## Fixes Applied

| # | Issue | Fix |
|---|-------|-----|
| 1 | `ro.php` was in root but `app.js` called `api/chat.php` | Moved backend to `api/chat.php` and deleted old `ro.php` |
| 2 | `require` path pointed to `../config.php` from root (wrong directory) | Now correct — `api/chat.php` is one level deep, so `../config.php` resolves properly |
| 3 | API key validation only checked for `'ضع_مفتاحك_هنا'`, missing empty string `''` | Added `GEMINI_API_KEY === ''` to the check in `api/chat.php` |
| 4 | `config.php` had an empty key `''` that bypassed validation | Changed default placeholder to `'ضع_مفتاحك_هنا'` to match the validation |


## Setup

1. Get an API key from [Google AI Studio](https://aistudio.google.com/app/apikey).
2. Open `config.php` and replace `'ضع_مفتاحك_هنا'` with your key.
3. Place the project in your web server directory (e.g., `htdocs/renad/`).
4. Open `index.html` in Chrome or Edge and start speaking.

## Notes

- Works best in Chrome or Edge (Web Speech API support).
- If you get SSL errors on free hosting, disable `CURLOPT_SSL_VERIFYPEER` in `api/chat.php`.
