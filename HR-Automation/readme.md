# 🚀 AI-Powered HR Automation Workflow (n8n)

An intelligent HR automation pipeline built using **n8n** that automatically processes incoming job applications, classifies resumes using AI, extracts structured candidate information, stores resumes in Google Drive, and logs candidate data into Google Sheets.

This workflow removes manual resume screening and organizes applicants automatically.

---

## 📌 Features

- 📩 Monitors job application emails (Gmail Trigger)
- 📎 Detects resume attachments
- ⚠️ Sends reminder email if resume is missing
- 📄 Extracts text from PDF resumes
- 🤖 Classifies candidate domain using AI
- 📂 Uploads resumes to role-based Google Drive folders
- 🧠 Parses structured candidate information using AI
- 📊 Appends candidate data to Google Sheets (role-based tabs)

---

## 🧠 AI Capabilities

### Resume Classification Categories

- MEAN/MERN  
- Web  
- Mobile  
- Flutter  
- UI/UX  
- AI  
- Dotnet  
- Marketing  
- CustomerService  
- DevOps  
- Other  

### Resume Parsing Fields Extracted

- Name  
- Email  
- Contact Number  
- Current Role  
- Current Salary  
- Current Company  
- Expected Salary  
- Notice Period  
- Years of Experience  
- University Name  
- LinkedIn Profile  
- GitHub Profile  

---

## 🏗️ Workflow Architecture

```
Gmail Trigger
     ↓
Check Attachment
     ↓
If No Resume → Send Reminder Email
     ↓
Extract Resume Content (PDF)
     ↓
AI Resume Classification
     ↓
Upload Resume to Google Drive (Role-based Folder)
     ↓
AI Resume Parsing
     ↓
Append Structured Data to Google Sheets
```

---

## 🖼️ Workflow Screenshot

<img width="1918" height="881" alt="image" src="https://github.com/user-attachments/assets/cebb1c07-c566-46c6-83b9-f4cee97c27d8" />


---

## 🛠️ Tech Stack

- n8n  
- Gmail API  
- Google Drive API  
- Google Sheets API  
- Groq LLM  
- Custom JavaScript Code Nodes  
- PDF Extraction  

---

## ⚙️ Setup Instructions

1. Import the workflow JSON into n8n.
2. Configure credentials:
   - Gmail OAuth2
   - Google Drive OAuth2
   - Google Sheets OAuth2
   - Groq API Key
3. Create Google Drive folders for each classification category.
4. Create a Google Sheet with tabs matching classification names.
5. Activate the workflow.

---

## 🎯 Use Cases

- HR teams handling high-volume applications  
- Recruitment agencies  
- Startups scaling hiring  
- Companies wanting AI-based resume screening  

---

## 🔮 Future Improvements

- Candidate scoring system  
- Interview scheduling automation  
- Slack / WhatsApp notifications  
- ATS integration  
- Recruitment dashboard analytics  

---

## 🤝 Contributing

Feel free to fork the repository and improve the workflow.

---

## 📄 License

This project is open-source and available under the MIT License.
