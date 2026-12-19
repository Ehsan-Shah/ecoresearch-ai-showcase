# EcoResearch AI

[![EcoResearch AI launch film: click to play](assets/banner.jpg)](https://ehsan-shah.github.io/assets/client-motion/ecoresearch-ai-launch.mp4)

<sub>Click the image to play the 82-second launch film. The file is also in this repository: [assets/launch-film.mp4](assets/launch-film.mp4).</sub>

**Your private, offline research assistant.**

EcoResearch AI keeps your notes, papers and lecture slides in one place and answers questions about them. Every answer cites the exact page it came from. The AI runs on your own computer, so your files are never uploaded and no outside AI service learns from your work.

> This repository is a public showcase. The product source code is private and is not published here.

## The problem

Study material ends up spread across folders, downloads and group chats. When you need one formula or one definition, you search for it again by hand. Cloud chatbots can help, but they need your files uploaded, and they can give a confident answer that is not in your material at all.

## What EcoResearch AI does

![Research Library: a PDF is added and indexed](assets/library.jpg)

| Area | What it does |
|---|---|
| Research Library | Add PDFs. Each one is read and indexed on your computer. |
| Page-cited answers | Research mode answers only from your own papers and shows the page each answer comes from. |
| It won't guess | If no passage in your library matches the question, it says so and gives no answer. |
| Chat mode | Talk to the local model directly, like a study partner, for explanations in simple words. |
| Calculators | 25 built-in calculators. The math is done by the calculator step by step, not by the AI model. |
| My Collections | Save answers, notes and formulas, and turn a chapter into a study set. |
| Private by design | The app talks only to your own computer. Files are never uploaded. |

![Private by design: nothing gets uploaded](assets/privacy.jpg)

![Research mode: an answer with its source page](assets/cited-answer.jpg)

![Not in your library: it tells you instead of guessing](assets/no-evidence.jpg)

![Chat mode: talk to it like a study partner](assets/chat.jpg)

![Calculator: worked out step by step](assets/calculator.jpg)

![My Collections: a chapter turned into a study set](assets/study-set.jpg)

<sub>All images are frames from the launch film, made with sample study notes.</sub>

## How it runs

```mermaid
flowchart LR
    U[Desktop window] --> W[React web app]
    W -->|/api on 127.0.0.1| A[FastAPI backend]
    A --> S[(SQLite + full-text index)]
    A --> F[Your PDFs on this computer]
    A --> L[Local AI<br/>Ollama]
```

Everything above runs on the user's own computer. There is no call to an outside AI API.

## Technology

| Layer | Stack |
|---|---|
| App | React, TypeScript, Vite, Tailwind CSS, in a desktop window |
| Backend | Python, FastAPI |
| Search | SQLite FTS5 full-text search, optional embeddings |
| Local AI | Ollama with an open-weight model |
| Delivery | One-file Windows installer |

## Engineering checks

- 136 automated backend tests passing.
- 25 calculators, checked against 23 solved examples from real course notes: all 23 match.
- Every answer in Research mode cites a real page from a stored document.

## Launch film

The 82-second launch film was made in code with Remotion (React), with voice-over, music and sound design. It shows the app's real features: the library, page-cited answers, the no-guessing answer, Chat mode, the calculator and My Collections.

## Status

Built for a university client in November 2026 and delivered as a one-file installer.

## Contact

For a demo, message me on LinkedIn: **[linkedin.com/in/ehsan-ali-shah](https://www.linkedin.com/in/ehsan-ali-shah)**

## License

Copyright (c) 2026 Ehsan Ali Shah. All rights reserved. See [LICENSE](LICENSE).
