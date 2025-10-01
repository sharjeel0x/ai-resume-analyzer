# AI Resume Analyzer

A simple AI-powered web app that checks resumes against job listings and gives you an ATS score + feedback.  
All frontend. No backend pain. Just React + some cool tools.

---

## 🛠️ Stack

- **React + TypeScript + Vite** → the usual modern frontend trio  
- **Tailwind CSS** → styling without the headache  
- **Zustand** → state management made easy (no context hell)  
- **Puter.js** → the secret sauce. Handles auth, file storage, and connects straight to AI models (GPT, Claude, OCR, etc.) without us spinning up a backend  

---

## ⚡ How It Works

- User uploads a resume (saved with Puter.js)  
- Paste a job description  
- Puter.js sends both to AI → AI does the heavy lifting  
- AI spits out an ATS score + feedback  
- Browser shows the results, nice and simple  

No backend, no server setup, no crying over API routes.  

---

## 🚀 Quick Start

```bash
git clone https://github.com/adrianhajdin/ai-resume-analyzer.git
cd ai-resume-analyzer
npm install
npm run dev
