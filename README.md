# SpendWise
This is my first project, an AI-powered personal finance tracker built with React (under Apache 2.0 Licenses), TypeScript, and the Gemini API.

---

## Origin

SpendWise evolved from a vanilla JavaScript Expense Tracker I built from scratch earlier. 
<br><br>
<img width="800" height="700" alt="sc1" src="https://github.com/user-attachments/assets/2ec56149-8f4f-400a-ba56-1c17678203b4" />
<br><br>
<img width="800" height="700" alt="sc2" src="https://github.com/user-attachments/assets/7a96ae87-3024-498b-9890-839048fa7392" />
<br><br>
After learning the foundamentals of Python and the Gemini API, I rebuilt it with Google AI Studio with better UI and an AI agent layer added on top.
<br><br>

<img width="850" height="650" alt="sc3" src="https://github.com/user-attachments/assets/a2cf1107-c7f9-4592-82f5-0bf848616e6b" />
<br><br>
<img width="800" height="700" alt="sc4" src="https://github.com/user-attachments/assets/42a02c9e-e6a4-43e2-82d7-3c22a9c64d24" />

<br><br>

## Features

- Track income and expenses across 10 categories
- Bar and pie chart visualizations
- Filter and search transactions by date, category, and type
- CSV export
- AI assistant powered by Gemini (consume tokens)

---

## Tech Stack

| Layer | Technology |
|---|---|
| Framework | React + TypeScript |
| Build tool | Vite |
| Styling | Tailwind CSS |
| Charts | Recharts |
| Animations | Framer Motion |
| AI | Google Gemini API |
| Runtime | Node.js |

---

## Run Locally

**Prerequisites:** <a href="https://nodejs.org/en/download">Node.js</a>
<br><br>
Install dependencies:
```
npm install
```

Create a `.env` file in the project root:
```
GEMINI_API_KEY="your-own-key-here"
APP_URL="http://localhost:####"
```
<img width="700" height="250" alt="sc5" src="https://github.com/user-attachments/assets/a0966cde-feaf-4290-b07e-f3e1121d9d29" />
<br><br>
Get a free Gemini API key at aistudio.google.com
<br>
Running without an API key will disable the AI assistant

<br><br>
<img width="450" height="325" alt="sc6" src="https://github.com/user-attachments/assets/6488067d-947d-4dc7-a08c-e5b8842dbc69" />

<br><br>
Run "npm run dev" to start the local development server, then open `http://localhost:####` in your browser.

```
npm run dev
```

