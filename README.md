# Developer Monster 👾

A beginner-friendly developer learning workspace with lessons, copyable code, a voice reader, a coding helper and official documentation links.

## Learning library

- **26 learning paths:** HTML, CSS, JavaScript, Python, React, TypeScript/TSX, Git & GitHub, Web & App Basics, Java, C, C++, C#, Go, Rust, PHP, SQL, Ruby, Kotlin, Swift, Dart, Bash, R, Lua, Scala, Perl and Solidity.
- **520 lessons:** 20 lessons per path, covering first steps, values and types, decisions, loops, functions, collections, errors, files, libraries, project organisation, testing and mini-project practice.
- Each lesson has an explanation, a code example, a practice challenge, common mistakes, personal notes and a link to official documentation.
- **Read-aloud controls:** use the browser/device speech voices to read the lesson explanation and code. Voice quality and available voices depend on the device and browser.
- **268+ copyable snippets** across the learning paths.
- **Quick reference**, keyboard shortcuts and a searchable lesson library.
- **HTML/CSS/JavaScript playground:** try front-end code in a sandboxed preview.
- **Smart offline code helper:** generate starter examples, get basic concept explanations, explain pasted code and check a few common mistakes. It is a local rule-based helper, not a live AI model and not a full compiler.
- Progress and notes are stored in local browser storage on the device.

## Run locally

Download the repository and open `index.html` in a modern browser. No build tools, package installation or sign-in are required.

## Publish with GitHub Pages

The deployment workflow is in `.github/workflows/pages.yml`.

**One-time repository setup:** open [Settings → Pages](https://github.com/AIexploreraarush/Developer-Monster/settings/pages), choose **GitHub Actions** under **Build and deployment → Source**, and save. Then open [Actions](https://github.com/AIexploreraarush/Developer-Monster/actions), select **Deploy Developer Monster to GitHub Pages**, and run the workflow (or rerun the latest failed run). Later pushes to `main` deploy automatically.

## Sources

The Sources section inside the site links to official language references and documentation, including MDN, Python, React, TypeScript, Oracle Java, cppreference, Microsoft C#, Go, Rust, PHP, PostgreSQL, Ruby, Kotlin, Swift, Dart, GNU Bash, R, Lua, Scala, Perl and Solidity.

## Privacy and limitations

- No account or sign-in is required.
- Lesson progress and notes stay in the browser's local storage. They are not synced to other devices.
- The code playground runs user HTML/CSS/JavaScript in a sandboxed preview frame.
- Browser speech synthesis reads the lesson and code aloud. It uses voices provided by the browser or operating system; the app does not bundle a paid voice.
- The offline helper is a useful starter assistant, but it does not connect to ChatGPT or another live AI service. A true AI connection would need a secure backend and protected API credentials.
