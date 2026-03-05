# ⚡ ResumeForge AI

> Transform your raw work experience into a professional, ATS-optimized resume using Google Gemini AI — in under 30 seconds.

![Tech Stack](https://img.shields.io/badge/React-18-blue) ![Node.js](https://img.shields.io/badge/Node.js-20-green) ![Express](https://img.shields.io/badge/Express-4-lightgrey) ![Gemini](https://img.shields.io/badge/Gemini-AI-orange)

---

## 🚀 Features

- **AI-Powered Writing** — Gemini transforms rough notes into polished, quantified bullet points
- **ATS Optimized** — Keywords and formatting that pass Applicant Tracking Systems
- **PDF Download** — Pixel-perfect PDF via Puppeteer (headless Chrome)
- **Live Preview** — See your resume before downloading
- **Multiple Sections** — Experience, Education, Skills with dynamic add/remove
- **Prompt Injection Protection** — Input sanitization before AI calls

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React 18, Vite, Axios |
| Backend | Node.js, Express |
| AI | Google Gemini 1.5 Flash |
| PDF | Puppeteer (headless Chrome) |
| Styling | Custom CSS with CSS Variables |

---

## 📦 Project Structure

```
ResumeForgeAI/
├── client/                    ← React frontend
│   ├── src/
│   │   ├── components/
│   │   │   ├── ResumeForm.jsx       # Input form
│   │   │   └── ResumePreview.jsx    # Resume display
│   │   ├── App.jsx                  # Main app + state
│   │   ├── App.css                  # All styles
│   │   └── main.jsx                 # Entry point
│   └── package.json
│
├── server/                    ← Node.js backend
│   ├── routes/
│   │   └── resume.js               # API endpoints
│   ├── services/
│   │   ├── aiService.js            # Gemini AI integration
│   │   └── pdfService.js           # Puppeteer PDF generation
│   ├── templates/
│   │   └── resumeTemplate.js       # HTML resume template
│   └── index.js                    # Express server
│
├── .gitignore
└── README.md
```

---

## ⚙️ Setup & Installation

### Prerequisites
- Node.js 18 or higher
- A free Gemini API key (get it at [aistudio.google.com](https://aistudio.google.com/app/apikey))

### 1. Clone the repository
```bash
git clone https://github.com/yourusername/ResumeForgeAI.git
cd ResumeForgeAI
```

### 2. Set up the Backend
```bash
cd server
npm install

# Create your environment file
cp .env.example .env

# Open .env and add your Gemini API key:
# GEMINI_API_KEY=your_key_here
```

### 3. Set up the Frontend
```bash
cd ../client
npm install
```

### 4. Run the Application

**Terminal 1 — Backend:**
```bash
cd server
npm run dev
# Server starts at http://localhost:3001
```

**Terminal 2 — Frontend:**
```bash
cd client
npm run dev
# App opens at http://localhost:5173
```

---

## 🔌 API Endpoints

### `POST /api/resume/generate`
Generates AI-enhanced resume content from raw user input.

**Request body:**
```json
{
  "personalInfo": { "fullName": "...", "email": "...", ... },
  "experiences": [{ "company": "...", "title": "...", "description": "..." }],
  "education": [{ "school": "...", "degree": "..." }],
  "skills": ["React", "Node.js"]
}
```

**Response:**
```json
{
  "success": true,
  "resume": {
    "personalInfo": { "summary": "AI-generated summary..." },
    "experiences": [{ "bullets": ["Led team of...", "Reduced latency by..."] }]
  }
}
```

### `POST /api/resume/download`
Converts resume JSON to PDF and returns binary file.

**Request body:** `{ "resume": { ...resume object... } }`  
**Response:** `application/pdf` binary

---

## 🔒 Security Notes

- **Never commit `.env`** — it contains your API key
- Input sanitization prevents prompt injection attacks
- CORS is configured to only allow the frontend origin
- Request size is limited to 10MB

---

## 🏗️ How to Scale

For production at scale:
1. **Queue PDF jobs** with Bull + Redis (Puppeteer is memory-heavy)
2. **Cache AI responses** in Redis using MD5 hash of input as key
3. **Rate limit** with `express-rate-limit` (e.g. 5 requests/hour per IP)
4. **Deploy** backend on Railway/Render, frontend on Vercel

---

## 📝 Interview Talking Points

**30-second pitch:**
"ResumeForge AI is a full-stack app that uses Google Gemini to turn rough career notes into professional resumes. React frontend, Node/Express backend, Puppeteer for PDF generation."

**Technical challenges solved:**
- JSON parsing robustness (AI sometimes wraps response in markdown)
- Puppeteer memory leak prevention via `try/finally` browser cleanup
- Prompt injection protection via input sanitization
- Controlled React form state across dynamic add/remove sections

---

## 📄 License

MIT — use freely for learning and portfolio projects.
