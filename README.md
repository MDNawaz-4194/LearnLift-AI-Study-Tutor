# LearnLift – AI-Powered Study Tutor

LearnLift is a browser-based educational prototype designed to help students understand academic topics, practise with quizzes, and review basic learning progress. The project is conceptually aligned with **United Nations Sustainable Development Goal 4: Quality Education**.

## Current features

- **Tutor Chat:** Ask academic questions and receive conversational explanations.
- **Edit & Regenerate:** Edit an earlier question and regenerate the answer from that point in the conversation.
- **Adaptive Quiz:** Generate a quiz set with easy, medium and hard levels (the generator targets five questions per level).
- **Answer feedback:** See whether an answer is correct and receive an explanation.
- **Progress tracking:** View locally stored quiz attempts and correct answers.
- **Multi-subject support:** Mathematics, Science, Computer, English, Accounts, Economics, Statistics, Finance, History, Geography and Political Science.
- **AI provider fallback:** The source is configured to try Groq first and Gemini as a backup, then use limited built-in offline content where available.

> This is a learning prototype, not a production-ready education service. AI answers and generated questions may contain errors and should be checked against trusted learning materials.

## Run locally

1. Download or clone this repository.
2. Open `index.html` in a modern browser.
3. To use hosted AI responses, enter your own provider API key in the in-app settings and save it locally in your browser.
4. Without provider keys, only the limited built-in offline content is available.

No build step is required for the current single-file prototype.

## API key and privacy warning

The current prototype sends requests directly from browser JavaScript to the configured AI provider. Keys entered in the page are stored in browser `LocalStorage`. **This is not secure for public production use**: browser-stored keys can be inspected by someone with access to the browser or page scripts.

- Never commit API keys to this repository.
- Never put a personal API key in `index.html`, screenshots, issues or documentation.
- Do not enter confidential or sensitive personal information into the tutor.
- Before a public launch, move provider calls to a backend/serverless function and keep credentials in server-side environment variables.
- Explain to users what information is sent to the selected AI provider.

GitHub Pages can host the static front end, but it cannot by itself keep provider API keys secret. Do not publish a live AI-enabled version that relies on users sharing or embedding a private key.

## Technology

- HTML5
- CSS3
- JavaScript
- Browser Fetch API / streaming responses
- Groq API integration (primary in the current source)
- Google Gemini API integration (backup in the current source)
- Browser `LocalStorage` for local progress and settings

The source currently contains provider model identifiers as configuration values. Provider model availability can change; verify current provider documentation before relying on a specific model.

## Project structure

```text
LearnLift-AI-Study-Tutor/
├── index.html
├── README.md
├── LICENSE
└──.gitignore/
    ├── LearnLift_Project_Report.docx
    ├── LearnLift_Technical_Documentation.docx
    └── LearnLift_System_Architecture.png
```

## Known limitations

- Offline answers and questions are limited to the content bundled in the HTML file.
- The quiz requests five questions per difficulty level, but offline fallback content may provide fewer unused questions.
- Duplicate prevention checks question wording and cannot guarantee that semantically similar questions will never recur.
- Progress is stored in the current browser and does not sync across devices.
- The current difficulty progression is structured; it is not a validated adaptive assessment model.
- Provider calls and model identifiers need current live verification.
- Browser-side API key storage is unsuitable for production deployment.

## Evaluation status

Initial user-run checks reported fast responses and simple, understandable explanations. Five sample answers were reviewed qualitatively across Corporate Finance, World War I, the Indian Constitution, Photosynthesis and Plate Tectonics. This is preliminary evidence only; a full, controlled provider comparison and complete accuracy evaluation have not yet been completed.

Do not describe preliminary observations as statistically validated performance results.

## GitHub upload steps

1. Sign in to GitHub and create a new repository named `LearnLift-AI-Study-Tutor`.
2. Choose **Public** only if you are comfortable making the source code and documentation public. Do not include API keys or private information.
3. Upload `index.html`, `README.md` and the `docs` folder from this package, or use Git to push the folder.
4. Check the repository page and confirm that the README renders and all documentation files open.
5. If you later enable GitHub Pages, remember that it hosts static files only; it does not secure API credentials. Add a secure backend before offering public AI access.

## Documentation

See the 

1. [Download Project Report](./LearnLift_Project_Report.docx)
2. [Download Technical Documentation](./LearnLift_Technical_Documentation.docx)
3. [View Architecture Diagram](./LearnLift_System_Architecture.png),
   
   folder for the project report, technical documentation and system architecture diagram.
