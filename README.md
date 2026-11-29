# ASU Support

**Live Site:** [https://asu-support.netlify.app](https://asu-support.netlify.app)

ASU Support is a bilingual (Arabic/English) website I built for students in the Faculty of Information Technology (FIT) at Applied Science Private University. It puts the links and info students constantly look for in one place: study plans, registration guides, question banks, university email benefits, and a searchable list of professors' offices, emails, and office hours.

Because professors' office hours change every semester, keeping the list updated manually was taking too much time. To fix that, I built an AI-assisted upload workflow directly into the site. Any student can take a photo of the schedule on a professor's office door and upload it. The backend reads the photo using the Gemini API, rejects blurry or random images, emails me the extracted data along with the original photo, and lets me edit and approve it straight into GitHub without using any Netlify build credits.

---

## Table of Contents
1. [What the Website Does](#what-the-website-does)
2. [How the System Works](#how-the-system-works)
3. [Tech Stack](#tech-stack)
4. [Step-by-Step Workflow (With Clips)](#step-by-step-workflow-with-clips)
5. [Why I Built It This Way](#why-i-built-it-this-way)
6. [Security Setup](#security-setup)
7. [Project Files](#project-files)
8. [Environment Variables & Running Locally](#environment-variables--running-locally)
9. [Problems I Ran Into & How I Fixed Them](#problems-i-ran-into--how-i-fixed-them)

---

## What the Website Does

- **Professor Directory & Search (`search.js`):** Lets students quickly search IT faculty members by name, department, office number, email, and weekly office hours.
- **Arabic & English Support:** Designed around how ASU students actually search for info on campus.
- **Student Resources Hub:** Quick links to study plans, registration instructions, OneDrive question banks, student email perks, and university portals.
- **Photo-to-Schedule Submission:** Students can upload a photo of an office hours sheet instead of typing anything out.
- **Admin Review Page (`approve.html`):** A private review page where I can check for duplicates, fix any AI typos, preview the exact changes, and push the update live.

---

## How the System Works

Instead of paying for or maintaining a separate database, the project uses Netlify Functions for the backend logic and stores the data directly in `professors.json` inside this GitHub repository.

```mermaid
flowchart TD
    A["Student uploads door photo on index.html"] --> B["Netlify Function: extract.js"]
    B --> C["Gemini API reads image & returns JSON"]
    C --> D{"Is the photo clear & valid?"}
    D -- "No (blurry, dark, or unrelated)" --> E["Returns 400 error asking student to retake photo"]
    D -- "Yes" --> F["Resend sends email with JSON, original photo, & approval link"]
    F --> G["Admin opens approve.html"]
    G --> H["Fetches latest professors.json & checks for existing match"]
    H --> I["Admin checks against photo, edits fields, & views live diff"]
    I --> J["Netlify Function: commit.js"]
    J --> K{"Admin password correct?"}
    K -- "No" --> L["Blocked (401 Unauthorized)"]
    K -- "Yes" --> M["GitHub API updates professors.json with [skip netlify]"]
    M --> N["Live site fetches updated JSON from GitHub Raw (0 Netlify credits)"]
```

---

## Tech Stack

| Part | Tools Used | What It Handles |
| :--- | :--- | :--- |
| **Frontend** | HTML, CSS, Vanilla JavaScript | Main site UI, professor search (`search.js`), and the approval page (`approve.html`) |
| **Backend** | Netlify Functions (Node.js) | Runs `extract.js` and `commit.js` server-side so API keys are never exposed in browser code |
| **AI / OCR** | Google Gemini API (`gemini-3.5-flash-lite`) | Reads Arabic/English schedule photos and returns structured JSON |
| **Email** | Resend API | Sends me the approval email with the student's original photo attached |
| **Data Storage** | GitHub REST API + GitHub Raw | Stores `professors.json` with full edit history and serves live data to the site |
| **Hosting & Testing** | Netlify + Netlify CLI | Hosts the site/functions and lets me test functions locally |

---

## Step-by-Step Workflow (With Clips)

### 1. Student Uploads a Photo (`netlify/functions/extract.js`)
1. On the homepage, the student clicks **Update Hours (Upload Photo)** and selects an image from their phone or laptop.
2. The browser converts the image to Base64 and sends a `POST` request to `/.netlify/functions/extract`.
3. `extract.js` checks that the request and environment variables are valid, pulls out the image's MIME type and Base64 data, and sends it to the Gemini `generateContent` endpoint using the `x-goog-api-key` header and `responseMimeType: "application/json"`.
4. **Extraction rules in the prompt:**
   - Pulls the professor's Arabic name, department (`location`), office number, and Sunday-to-Thursday office hours.
   - Ignores class/lecture schedules on the same sheet so only actual office hours get saved.
   - Converts 24-hour times into 12-hour format (like `"12:00 - 2:00"`) and sets empty days to `null`.
5. **Blurry / bad photo check:**
   - Before sending any email, `extract.js` checks if Gemini marked `"readable": false`, couldn't find a name, or didn't find at least one time slot.
   - If the photo is blurry, cropped, too dark, or not a schedule at all, the function stops right there and returns a `400` error in Arabic telling the student to retake the photo. That keeps bad uploads out of my inbox and avoids wasting email limits.

https://github.com/user-attachments/assets/6d9b80bd-41fb-46b4-a937-42d207c95144

---

### 2. Verification Email (Resend)
I didn't want AI output going straight to the live website unchecked, so valid submissions go to my email first:

1. `extract.js` removes the internal `readable` and `reason` flags, then encodes the cleaned JSON as Base64 inside an `approve.html?data=...` link.
2. Using the **Resend API**, it sends me an email with:
   - The extracted JSON so I can glance at what Gemini read.
   - The **original uploaded photo attached** (`office-hours.jpg` / `.png` / etc.) so I can zoom in and verify the numbers and spelling myself.
   - A **Review & Approve** button that opens the pre-filled form.

<img width="350" alt="Approval Email Screenshot" src="https://github.com/user-attachments/assets/33b41e07-97e9-4bea-86a5-773c244f60b1" />

---

### 3. Admin Review & Live Update (`approve.html` + `netlify/functions/commit.js`)
1. When I click **Review & Approve**, `approve.html` decodes the data from the URL and fetches the current `professors.json` directly from GitHub Raw.
2. It checks if the professor is already in the file (flagging whether this is an **Update** or a **New Entry**), lets me edit any field manually if Gemini misread a letter or time, and shows a live diff of old vs. new values.
3. Once everything matches the photo, I enter my admin password and click **Approve & Push to GitHub**.
4. `commit.js` verifies `ADMIN_PASSWORD` on the server, fetches the current `professors.json` and its Git `sha` via the GitHub REST API, safely merges the update without wiping other fields, and commits the file to `main`.
5. The commit message automatically ends with **`[skip netlify]`**, so GitHub updates the file without triggering a Netlify site rebuild.

https://github.com/user-attachments/assets/2a074b7c-c8b1-4d2b-8e1b-790c24763090

---

## Why I Built It This Way

### Saving Netlify Build Credits (0 Credits Per Approval)
Netlify's Free plan gives 300 credits per month, and every full site deploy takes 15 credits. At first, every time I approved a single professor's hours, committing to GitHub triggered a new Netlify deploy. Approving just 20 updates in a month would have used up all 300 credits and paused the site.

To stop that from happening:
- `commit.js` adds `[skip netlify]` to the end of every approval commit message (for example, `Update <Name> via AI Approval [skip netlify]`), which tells Netlify to ignore data-only commits.
- Both `search.js` and `approve.html` fetch `professors.json` directly from GitHub Raw with a timestamp query to avoid stale browser caching:
  ```javascript
  fetch(`[https://raw.githubusercontent.com/naheelalhaddad/ASUSupport/main/professors.json?t=$](https://raw.githubusercontent.com/naheelalhaddad/ASUSupport/main/professors.json?t=$){Date.now()}`)
  ```
- Now, approved updates show up on the live site within a couple of minutes for **0 Netlify build credits**. I only spend deploy credits when I actually change code files like `index.html`, `search.js`, or the functions.

### Using GitHub Instead of a Database
Keeping `professors.json` in GitHub costs nothing to host, needs zero database maintenance, and automatically gives me a full commit history so I can see every change or revert a mistake in seconds.

### Manual Approval + Attached Photo
Door sheets often have glare, crooked angles, or handwritten notes. Attaching the original photo to the approval email and previewing a diff in `approve.html` gives me the speed of AI extraction without risking wrong hours going live for students.

---

## Security Setup

- **No keys in frontend code:** `GEMINI_API_KEY`, `RESEND_API_KEY`, `GITHUB_TOKEN`, and `ADMIN_PASSWORD` are stored strictly in Netlify's server-side environment variables and only accessed inside `netlify/functions/`.
- **Limited GitHub token permissions:** `GITHUB_TOKEN` is a fine-grained Personal Access Token restricted to only the `ASUSupport` repository with `Contents: Read and write` access.
- **Header authentication for Gemini:** The `AQ.` Gemini key is sent in the `x-goog-api-key` header (with `.trim()` to avoid whitespace issues) rather than sitting in the URL query string.
- **Safe local dev:** `.env` and `node_modules/` are listed in `.gitignore` so local keys are never accidentally pushed to GitHub.

---

## Project Files

```text
ASUSupport/
├── index.html                  # Main website page & photo upload button
├── approve.html                # Admin review page (duplicate check, editable form, live diff)
├── community.html              # Student community & resources page
├── email.html                  # University email benefits page
├── plans.html                  # IT faculty study plans page
├── registration.html           # Course registration guide page
├── search.js                   # Loads live professors.json from GitHub Raw & handles search
├── i18n.js                     # Arabic/English translation switching
├── style.css                   # Main site styling
├── professors.json             # Professor directory data (names, offices, emails, hours)
├── package.json                # Node.js dependencies (Resend, etc.)
├── package-lock.json           # Locked dependency versions for Netlify builds
├── netlify.toml                # Netlify functions configuration
├── .gitignore                  # Keeps .env, node_modules, and .vscode out of Git
└── netlify/
    └── functions/
        ├── extract.js          # Gemini image extraction, readability check, & Resend email
        └── commit.js           # Password check & GitHub API commit with [skip netlify]
```

*(Note: adjust the file list above if you have additional CSS/HTML files in the root folder.)*

---

## Environment Variables & Running Locally

### Required Environment Variables

| Variable | Where It's Used | Purpose |
| :--- | :--- | :--- |
| `GEMINI_API_KEY` | `extract.js` | Calls the Google Gemini API |
| `RESEND_API_KEY` | `extract.js` | Sends approval emails via Resend |
| `NOTIFY_EMAIL` | `extract.js` | Email address that receives pending submissions |
| `ADMIN_PASSWORD` | `commit.js` | Password checked before committing to GitHub |
| `GITHUB_TOKEN` | `commit.js` | Fine-grained GitHub PAT (`Contents: Read and write` on `ASUSupport`) |

### Local Testing (0 Netlify Credits)

1. Install packages:
   ```powershell
   npm install
   ```
2. Create a local `.env` file in the root folder with the 5 variables above (no quotes around the values).
3. Run Netlify Dev:
   ```powershell
   npx netlify-cli dev --functions netlify/functions
   ```
4. Open `http://localhost:8888` to test uploads and functions locally before pushing.

---

## Problems I Ran Into & How I Fixed Them

- **Gemini `AQ.` key `401 / API key not valid` error:** My key started with `AQ.` instead of the older `AIza` format, and passing it in `?key=` failed. Testing it directly in PowerShell confirmed the key itself was valid, so I switched `extract.js` to pass it in the `x-goog-api-key` header with `.trim()`.
- **Burning Netlify credits on every approval:** Realized each GitHub commit was triggering a 15-credit deploy. Fixed it by appending `[skip netlify]` in `commit.js` and switching `search.js` and `approve.html` to fetch `professors.json` from GitHub Raw.
- **Blurry or unrelated photos reaching my inbox:** Initially Gemini would guess or return empty fields for unclear images and still send an email. Added a `readable` check in the prompt and `extract.js` to reject unclear uploads with a `400` error before Resend runs.
- **GitHub `Resource not accessible by personal access token` error:** My fine-grained token didn't have write access to repository contents. Updated the existing token's `Contents` permission to `Read and write` in GitHub Developer Settings so it started working immediately without needing a new deploy.

---

## Contact

Built and maintained by **Naheel Al-Haddad** (IT Faculty, ASU).  
Email: `202411124@students.asu.edu.jo`
