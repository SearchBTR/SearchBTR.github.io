# SearchBTR

SearchBTR is a browser-based query router. It takes one text query, chooses web search or an AI assistant, and opens the selected provider with the query. It is implemented as static HTML, CSS, and JavaScript, so the routing page does not need a backend or an API key.

Its main design goal is to keep simple factual questions in web search while sending requests that call for computation, synthesis, or creation to an AI assistant. SearchBTR uses local rules for that choice and for a small set of query rewrites. Users can override the automatic route with the on-page Search / AI control or a `+search` / `+ai` suffix. A whole query wrapped in double quotes requests an exact phrase search.

SearchBTR supports Google, Bing, DuckDuckGo, Brave Search, ChatGPT, Claude, Perplexity, and Gemini through Google AI Mode. Provider and theme preferences are saved locally in the browser. Queries are sent directly to the selected provider through its URL; SearchBTR does not proxy the query.

## Project files

- [SearchBTR.html](SearchBTR.html) — the application
- [SearchBTR-docs.html](SearchBTR-docs.html) — detailed behavior, routing rules, query handling, and browser setup

For the implementation walkthrough and demo hosting command, see the [SearchBTR documentation](SearchBTR-docs.html).
