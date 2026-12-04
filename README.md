<div align="center">

# A'thif Uzair

**Computer Science student at IIUM, specializing Artificial Intelligence · building practical web apps and intelligent systems**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0f6b66?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/athif-uzair-5194a0389/)
[![SlipSnap](https://img.shields.io/badge/SlipSnap-live-0f6b66)](https://slipsnap.pages.dev/)
[![openotes](https://img.shields.io/badge/openotes-GitHub-0f6b66)](https://github.com/tepjey/openotes)
[![Ko-fi](https://img.shields.io/badge/Support_on_Ko--fi-c9a46a?logo=kofi&logoColor=white)](https://ko-fi.com/athifuzair)

</div>

## About

I'm a student at the International Islamic University Malaysia (IIUM). I build tools that solve problems I and my friends run into on campus, then ship them, support them and keep them running. My work covers front-end and full-stack web development, local AI and speech/vision pipelines, payments and deployment, and machine learning coursework.

## Featured: SlipSnap

<a href="https://slipsnap.pages.dev/"><img src="https://raw.githubusercontent.com/tepjey/iium-schedule-converter/main/assets/og-image.png" alt="SlipSnap: an IIUM confirmation slip turned into a weekly timetable on a phone lock screen" width="640" /></a>

[**SlipSnap**](https://slipsnap.pages.dev/) turns an IIUM course registration confirmation slip into a weekly timetable or a phone lock screen wallpaper. It is free for every IIUM student, and the slip is read in the browser, so it is never uploaded.

- **Slip parser.** Reads the PDF with pdf.js and rebuilds the table from text positions. It handles the degree and foundation (CFS) layouts, wrapped titles, repeated slots, exempted courses and AM/PM that the slip prints inconsistently. Covered by snapshot tests on fake slips.
- **Timetable and wallpapers.** Themes, a Theme Studio, and presets for iPhones, Android phones and iPads. Saving works through the share sheet, including in-app browsers.
- **GPA and CGPA calculator.** Two grading scales, academic rules with their regulation references, a target planner, and integer-hundredths maths to avoid rounding errors.
- **SlipSnap Pro.** An optional RM5 one-time unlock, built on Stripe Checkout, with offline-verifiable signed keys, a revocation list, rate limiting and security headers.
- **Engineering.** React 19, Vite and Tailwind CSS 4. Cloudflare Pages and Functions. Vitest tests, linting and type checks on every push, with automatic deploys through GitHub Actions to a live site and a beta channel.
- **Support.** Student reports are read, reproduced and fixed, with the fix tested against the exact rows they sent.

The original [IIUM Schedule Converter](https://github.com/tepjey/iium-schedule-converter) address now redirects to SlipSnap.

## Featured: openotes

<a href="https://github.com/tepjey/openotes"><img src="https://raw.githubusercontent.com/tepjey/openotes/main/docs/hero-banner.png" alt="openotes: turn lectures, videos, audio recordings, and slide decks into structured study notes locally" width="640" /></a>

[**openotes**](https://github.com/tepjey/openotes) runs locally on Windows and transforms live lectures, YouTube videos, Shorts, Reels, TikToks, audio recordings, and `.pptx` / `.pdf` slide decks into structured Markdown, PDF, and Word study notes.

- **Background lecture recorder.** Auto-detects Google Meet, Zoom, Teams, Discord, and open browsers; records the target window occlusion-free via Windows Graphics Capture with isolated app audio (WASAPI process-tree loopback), optional mic, Audio-only mode, auto-stop timer, a clickable Dynamic Island status pill, native Windows alerts, and attached reference slides or YouTube links.
- **Local speech-to-text & OCR.** Uses video captions when available, falls back to GPU/CPU ASR (**NVIDIA Parakeet TDT 0.6B v3**, **Whisper Large v3**, and **Malaysian Whisper Large v3 Turbo** for Malay/Manglish), and runs frame sampling with **EasyOCR / Tesseract** plus vision figure analysis.
- **Study workspace.** Clickable video timestamps, inline Markdown/visual editing, `.md` / `.pdf` / `.docx` export, note style presets, and a side-by-side **Ask AI** chat panel powered by **Ollama / LM Studio** (offline) or **OpenRouter**.
- **Engineering.** FastAPI, Python, PyTorch (CUDA), ONNX Runtime, FFmpeg, `windows-capture`, and a vanilla HTML/CSS/JS glassmorphism workbench.

## Currently developing

| Project | Status |
| --- | --- |
| **[openotes](https://github.com/tepjey/openotes)** | Active. Expanding local-first lecture capture and study note synthesis — recently added occlusion-free background window recording, isolated app audio, reference slide attachments, and Malaysian Whisper STT. |
| **AURA 2.0** | Active. Version 2 is a full rewrite of my competition prototype: a React and TypeScript interface on a FastAPI backend, with mood-aware chat in English and Bahasa Melayu, flashcards and quizzes, a study planner and a focus timer, all running on your own computer. Now building a Windows desktop "notch" for it: a small black pill at the top of the screen that shows the time, glows in your mood colour and expands into a focus timer, mood check-in, calendar and quick chat. |
| **[SlipSnap GPA and CGPA calculator](https://slipsnap.pages.dev/cgpa)** | Live and still growing. It supports both the existing and the revised IIUM grading scales, a target planner, and Pro extras such as saved "what if" scenarios, plan images and CSV or PDF export. Next: more checks against the academic regulations. |
| **Rakaat Counter** | In development. A simple counter that keeps track of your rakaat during prayer. |
| **SlipSnap theme requests** | Planned. Pro users could request a theme, and the best requests become built-in themes, such as a kulliyyah's colours or a student society's branding. |

## Other projects

| Project | What it is | Stack |
| --- | --- | --- |
| **[AURA](https://github.com/tepjey/AURA)** | **Top Silver Award at CFS IIUM Youth Innovation Competition (YIC) 2025 and Silver Medal at PITRAM 2025 (UniSZA).** A private, local-first study companion. It reads mood through the webcam, chats in English or Bahasa Melayu with Gemini, turns notes into flashcards and quizzes, plans a study timetable and runs a focus timer. | React, TypeScript, FastAPI, Python, Gemini, Electron |
| **Facial Expression Recognition** | Course project for BICS 2303 Intelligent Systems (group work). Classifies seven emotions by comparing pixel features against landmark geometry ratios across SVM, Decision Tree and Random Forest models, with an interactive interface. | Python, dlib |
| **IIUM GardenGigs** | Group project for System Analysis and Design: a campus micro-employment platform with verified profiles, wage transparency and a payment flow, backed by UML models and a cost analysis. | HTML, CSS, JavaScript |
| **Ringside** | Website and interactive macro bowl builder for a restaurant in Kuching. | React, TanStack Router, Tailwind CSS, Framer Motion |
| **JBR Bundle portal** | Branch locator, store directory and wholesale quotation portal for a business. | TypeScript, React |
| **[Cafe website template](https://github.com/tepjey/rbsb-website)** | Responsive cafe site template with dark mode, menu filtering and AI integration support. Public. | HTML, CSS, JavaScript |

## Skills

**Languages:** JavaScript · TypeScript · Python · HTML · CSS
**Front end:** React · Vite · Tailwind CSS · Framer Motion · Electron
**Back end and data:** FastAPI · Cloudflare Pages Functions · Stripe
**AI & media:** PyTorch · CUDA · ONNX Runtime · Ollama · FFmpeg · Windows Graphics Capture
**Tooling:** Git · GitHub Actions · Vitest · ESLint · Ruff · Cloudflare · Vercel · Remotion

## Get in touch

The best way to reach me is [LinkedIn](https://www.linkedin.com/in/a%E2%80%99thif-uzair-5194a0389/). If you use SlipSnap and something looks wrong, the app has a "Report this problem" button.
