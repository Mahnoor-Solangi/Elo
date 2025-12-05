# **ELO – AI Email Assistant Chrome Extension**

*Write clearer, faster, and more personalized emails with one click.*


## 🚀 **Overview**

**ELO** is an AI-powered Chrome extension designed to help users write professional, context-aware emails instantly.
It improves grammar, tone, clarity, and personalization using AI and light data scraping.
ELO works directly inside **Gmail** and **LinkedIn**, giving users real-time writing assistance without leaving the page.

> **Note:**
> ELO is a private project. The full source code is not shareable or downloadable.
> However, I provide a **complete working demo** to show how all features function.


## ✨ **Key Features**

* AI-powered rewriting and email improvement
* Grammar, tone, and clarity enhancement
* Context-based suggestions using page data
* One-click integration inside Gmail & LinkedIn
* Lightweight scraping for names, titles, and company details
* Simple UI with fast response
* Secure on-demand text processing


## 🧠 **How ELO Works**

### **1. Capture Text**

ELO reads the selected text or current draft from Gmail/LinkedIn.

### **2. Add Context Using Light Scraping**

The extension automatically extracts basic details:

* Recipient name
* Job title
* Company
* Page context

This helps generate more accurate and personalized messages.

### **3. AI Rewrite Engine**

Text + context is sent to the backend AI service, where it is transformed into:

* A polished professional email
* Correct tone (formal, friendly, concise)
* Improved structure
* Optional rewritten variations


## 🛠️ **Tech Stack**

### **Chrome Extension (Frontend)**

* React.js
* Tailwind CSS
* Manifest V3
* Content Scripts

### **Backend**

* Node.js
* Express.js
* OpenAI API
* MongoDB (for user settings and caching)

### **Scraping Layer**

* DOM-based content scripts
* Optional Cheerio/Puppeteer for advanced scraping (private modules)


## 📦 **(Simplified) Project Structure**

> *Note: Only a structural overview is shared — codebase remains private.*

```
/elo-extension
 ├── content-scripts/
 ├── components/
 ├── services/
 ├── pages/
 └── manifest.json

/server
 ├── controllers/
 ├── routes/
 ├── services/
 ├── models/
 └── index.js
```


## 🔑 **Environment Variables (Backend)**

```
OPENAI_API_KEY=your_key
MONGODB_URI=your_uri
JWT_SECRET=your_secret
```


## ⚙️ **Installation (Demo Only)**

Since the code is private, the full installation steps are not publicly available.
However, in my video demo I showcase: https://www.loom.com/share/14a6ed3130354a569ee55a36f40c32db

* The extension interface
* How it integrates with Gmail & LinkedIn
* How AI suggestions are generated
* The backend workflow


## 🗺️ **Future Enhancements**

* Multi-tone rewriting (formal, friendly, concise)
* Sales-focused templates
* Grammar suggestions in real time
* Dashboard for usage analytics
* Expanded personalization options


## 🤝 **Note on Sharing**

The ELO codebase contains proprietary logic and API usage, so it cannot be uploaded publicly.
A full **working demo** is provided to showcase real functionality. https://www.tryelo.com/


## 📬 **Contact**

**Mahnoor Solangi**
Email: bushramahnoor6@gmail.com
Portfolio: https://bushramahnoor6.wixsite.com/my-portfolio/


