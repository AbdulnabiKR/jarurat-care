# Jarurat Care – Mini Healthcare Support Web App

A concept-level healthcare support web app built as an internship assignment for Jarurat Care's Full Stack Developer (AI-Enabled) role.

---

## 🛠 Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | Plain HTML5, CSS3, Vanilla JavaScript |
| Hosting | Netlify (drag & drop deploy) |
| AI Feature | Rule-based FAQ chatbot (no backend required) |
| Fonts | System UI stack |

No frameworks, no build tools — intentionally simple and deployable in seconds.

---

## ✨ Features

### 1. Multi-tab Registration Form
Three form modes in one page:
- **Patient / Family** — captures name, phone, city, support type, and description
- **Volunteer** — captures profession, availability, languages, city
- **General Contact** — name, email, subject, message

### 2. AI Feature — Smart FAQ Chatbot
The AI Help Desk chatbot:
- Answers common health and service questions instantly (24/7)
- Supports keyword-based intent detection (volunteer, medicine, doctor, costs, documents, contact)
- Shows typing animation for a realistic UX
- Includes quick-reply chips for common questions
- Falls back gracefully to helpline info for unrecognised queries

**AI idea:** The next evolution would plug this into a real LLM API (e.g. Claude/GPT) to handle open-ended health queries in Hindi and English, auto-triage patient urgency, and send WhatsApp notifications to nearby volunteers.

### 3. Additional UX
- Sticky responsive navigation
- Stats bar (patients helped, volunteers, cities)
- Services section with hover cards
- Toast notification on form submit
- Mobile-responsive layout

---

## 🏥 NGO Use-Case

Jarurat Care bridges healthcare access gaps for underserved communities across India. This app serves three user groups:
1. **Patients / Families** who need help navigating the healthcare system
2. **Volunteers** (doctors, students, drivers) who want to contribute
3. **Partners / Donors** who want to get in touch

The AI chatbot reduces the load on human coordinators by handling FAQs around the clock.

---

## 🚀 Live Deployment (Netlify — 1 minute)

1. Go to [netlify.com](https://netlify.com) and sign up (free)
2. Click **"Add new site" → "Deploy manually"**
3. Drag the `index.html` file into the upload area
4. Your live URL is ready instantly (e.g. `https://jarurat-care-xyz.netlify.app`)

---

## 📁 Project Structure

```
jarurat-care/
└── index.html   ← entire app (single file)
└── README.md    ← this file
```

---

*Note: This is a concept prototype. We evaluate clarity and effort, not perfection.*
