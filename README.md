# ChronoLife

A visualisation of your lifetime passing, down to the millisecond, set against historical events and quotes. The app is in Polish.

**Aplikacja / Live app:** https://margib.github.io/ChronoLife/

*Wizualizacja upływającego czasu życia z dokładnością do milisekundy, na tle wydarzeń historycznych i cytatów.*

## Run locally

Built with React, TypeScript and Vite. Requires Node.js.

```bash
npm install
npm run dev
```

The app ships with a built-in set of quotes. To generate new ones with the Gemini API, set `GEMINI_API_KEY` in `.env.local`. Use the key only locally: Vite puts it into the built JavaScript, where anyone can read it.
