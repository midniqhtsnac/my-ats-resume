# Malaysian ATS Resume Builder (.docx)

A lightweight, zero-backend single-page web application that generates **100% ATS-friendly, editable `.docx` resumes** tailored to Malaysian corporate standards.

## Features

- **3 Career Tiers** (dynamically adjusts form fields & `.docx` section order):
  - **Tier 1: Internship Application** (`Contact → Career Objective → Education → Academic/Technical Projects → Technical & Soft Skills → Co-curricular/Leadership → References`)
  - **Tier 2: Fresh Graduate** (`Contact → Professional Summary → Education → Internship & Part-Time Experience → Key Projects → Skills & Languages → Certifications → References`)
  - **Tier 3: Experienced Graduate** (`Contact → Professional Summary → Work Experience → Key Achievements & Projects → Education → Skills & Certifications → References`)
- **Natural, Non-AI Summary Generator**: Assembles a 2–3 sentence summary from your entered degree, university, target role, skills, and projects across 3 tones (`Direct & Practical`, `Project-Focused`, `Role-Specific`) with a **Shuffle Phrasing** option—free of corporate clichés.
- **Optional Profile Photo**: Toggleable passport-style photo cropper placed in a borderless top-right `.docx` header cell so ATS text parsing of your contact details remains intact.
- **Malaysian ATS Standards**:
  - Single-column body layout with standard fonts (`Calibri` or `Arial`, 10.5pt body).
  - Clean uppercase section headers with bottom borders, 0.65" margins, and zero text in headers/footers.
  - Built-in fields for City/State, CGPA, Language proficiency, and References.
- **Privacy-First**: All data is saved locally in your browser (`localStorage`), with JSON Export/Import backup.

## Usage

### Option 1: Single-File Offline Use
Open `malaysian_ats_resume_builder.html` directly in any modern browser.

### Option 2: Local Server
```bash
python3 -m http.server 8765
```
Then open `http://localhost:8765` in your browser.

### Option 3: Deploy Online (Desktop & Mobile)
1. Rename `malaysian_ats_resume_builder.html` to `index.html` inside a folder.
2. Upload the folder to **Cloudflare Pages** (Direct Upload) or push it to **GitHub Pages**.
