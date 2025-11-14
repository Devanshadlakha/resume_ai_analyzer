# Resume AI Analyzer  
An intelligent web application that analyzes your resume using AI and provides insights to improve your chances of selection.

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)  
[![Version](https://img.shields.io/badge/version-1.0.0-green.svg)](https://github.com/Devanshadlakha/resume_ai_analyzer)  
[![Built With](https://img.shields.io/badge/built%20with-React%20%7C%20TypeScript%20%7C%20Vite-blue)](https://github.com/Devanshadlakha/resume_ai_analyzer)

---

## 🚀 Table of Contents  
- [About the Project](#about-the-project)  
- [Features](#features)  
- [Tech Stack](#tech-stack)  
- [Getting Started](#getting-started)  
- [Usage](#usage)  
- [Screenshots](#screenshots)  
- [Roadmap](#roadmap)  
- [Contributing](#contributing)  
- [License](#license)  

---

## 🎯 About the Project  
Resume AI Analyzer is a modern web-application designed to help job-seekers improve their resumes and understand how an AI recruiter might view their CV. Upload your document (PDF/Word) or paste text, and receive instant feedback including grammar suggestions, keyword recommendations, readability score, ATS-compatibility check and a summary of strengths & weaknesses.

This project was built to bridge the gap between static resume builders and dynamic AI-powered career tools — enabling users to gain actionable insights before submitting their applications.

---

## 🔥 Features  
- ✅ Upload or paste your resume content  
- ✅ AI-driven grammar, style, and readability analysis  
- ✅ Keyword matching vs target job (customizable)  
- ✅ ATS-compatibility check (format & structure)  
- ✅ Overall “score” with improvement suggestions  
- ✅ Responsive UI with clean UX using Vite + React  
- ✅ TypeScript for type safety  
- ✅ Extensible architecture for future enhancements  

---

## 🛠 Tech Stack  
| Layer | Technology |
|-------|-----------|
| Frontend | React + TypeScript + Vite |
| Styling | Tailwind CSS or styled-components (choose your lib) |
| State Management | Redux Toolkit (if applicable) / React Context |
| AI / Text Analysis | OpenAI API (GPT-4 / GPT-3.5) or similar LLM |
| UI Components | Headless UI / Radix (optional) |
| Dev Tooling | Vite, ESLint, Prettier |
| Deployment | Netlify / Vercel (Frontend) + (Optional) Node.js Backend |
| Versioning | Git + GitHub |
| CI / CD | GitHub Actions (optional) |

---

## 🧑‍💻 Getting Started  
### Prerequisites  
- Node.js (v16+ or later)  
- Yarn or npm  
- A free API key from OpenAI (or whichever LLM provider you integrate)  

### Installation  
1. Clone the repo  
   ```bash
   git clone https://github.com/Devanshadlakha/resume_ai_analyzer.git  
   cd resume_ai_analyzer  
2. Install dependencies

npm install  


3. Create a .env file in the root directory and add your keys

VITE_OPENAI_API_KEY=your_openai_api_key_here  


4. Start the development server

npm run dev  


5. Open http://localhost:5173
 in your browser.

🎬 Usage

Upload your resume (PDF/Doc) or paste the text.

Click Analyze and wait for the AI feedback.

Review your score, suggestions, and keywords.

Make changes and re-analyze until satisfied.

Download the feedback or share results with recruiters.

🙏 Acknowledgments

Thanks to OpenAI
 for providing GPT API access.

Thanks to creators of React, Vite, and open-source tooling used here.

Inspired by job-seekers’ need for smarter resume tools.
