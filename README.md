# 📝 Jobfit-AI
AI-powered resume screener and job matcher built with MERN + GPT. Upload resumes, get summaries, and score candidate-job fit instantly.

An AI-powered web app that **summarizes resumes** and **matches them against job descriptions**.  
Upload a PDF resume + paste a job description → get an **AI-generated summary** and a **match score with explanation**.

🚀 Built with **MERN stack + OpenAI API (or Hugging Face)**.

---

## ✨ Features
- 📂 Upload PDF resumes (auto text extraction)
- 🤖 AI-generated summary (skills, education, experience in bullets)
- 🎯 Job fit score (1–10) with reasoning
- 💾 MongoDB storage for resumes & job descriptions
- 🌐 Deployed with Vercel (frontend) + Render/Heroku (backend)

---

## 🛠️ Tech Stack
- **Frontend:** React, TailwindCSS  
- **Backend:** Node.js, Express  
- **Database:** MongoDB Atlas  
- **AI/ML:** OpenAI API (GPT-4) or Hugging Face Transformers  
- **Other:** pdf-parse, Axios, CORS  

---

## 📸 Screenshots
*(Add your screenshots here once UI is ready)*  
Example layout:
- Left: Resume Summary  
- Right: Job Match Score + Explanation  

---

## ⚡ Live Demo
👉 [Live Demo Link](#) *(add Vercel link here after deployment)*  
👉 [Demo Video (90s)](#) *(YouTube or Loom link)*

---

## 🧑‍💻 Getting Started

### 1. Clone the repo
```bash
git clone https://github.com/PrasunKundu/ai-resume-screener.git
cd ai-resume-screener

Set up backend 
cd backend
npm install
Create a .env file inside backend/:

MONGO_URI=your_mongodb_atlas_uri
OPENAI_API_KEY=your_openai_api_key
PORT=5000


Run backend:

npm start

3. Setup frontend
cd frontend
npm install
npm start

4. Open app

Visit: http://localhost:3000
 🎉

📂 Folder Structure
ai-resume-screener/
│── backend/        # Express server + AI logic
│   ├── routes/     
│   ├── models/     
│   ├── utils/      
│   └── server.js
│
│── frontend/       # React + Tailwind UI
│   ├── src/        
│   └── public/     
│
└── README.md

🔮 Future Enhancements

✅ Export results as PDF (resume report)

✅ User authentication (JWT) → save multiple resumes

✅ Admin dashboard for recruiters

✅ Named entity recognition (NER) to extract key skills automatically

🤝 Contributing

Contributions are welcome! Fork this repo, make changes, and submit a PR.

📜 License

This project is open-source under the MIT License.

🙋 About Me

👋 Hi, I’m Prasun Kundu
 — a MERN + AI developer.
Currently building SaaS tools and open to remote dev roles / freelance gigs.
Let’s connect on LinkedIn
 or Twitter
.

---

This README hits both audiences:  
- **Recruiters/clients** → see screenshots, demo link, features right at the top.  
- **Developers** → clear setup steps, folder structure, future roadmap.  

Do you want me to also draft the **90-second demo script** you can record (screen + narration) to showcase this project professionally?

