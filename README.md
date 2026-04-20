[README.md](https://github.com/user-attachments/files/26884143/README.md)
# SpendWise 💸
An AI-powered personal finance tracker built with React, TypeScript, and the Gemini API.

---

## Origin

SpendWise evolved from a vanilla JavaScript Expense Tracker built from scratch — no frameworks, no libraries.

<img src="sc1.png" width="400" height="350" alt="Expense Tracker v1"/>
<img src="sc2.png" width="400" height="350" alt="Expense Tracker v1"/>

After learning Python and the Gemini API, the original project was rebuilt with Google AI Studio on a modern stack with an AI assistant added on top.

<img src="sc3.png" width="400" height="350" alt="SpendWise dashboard"/>
<img src="sc4.png" width="400" height="350" alt="SpendWise AI assistant"/>

---

## Features

- Track income and expenses across 10 categories
- Bar and pie chart visualizations
- Filter and search transactions by date, category, and type
- CSV export
- AI assistant powered by Gemini — reads your transaction data and provides personalized budgeting advice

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

**Prerequisites:** [Node.js](https://nodejs.org/en/download)

1. Install dependencies:
   ```
   npm install
   ```

2. Create a `.env` file in the project root:
   ```
   GEMINI_API_KEY="your-own-key-here"
   APP_URL="http://localhost:3000"
   ```
   Get a free Gemini API key at [aistudio.google.com](https://aistudio.google.com)

3. Run `npm run dev` to start the local development server, then open `http://localhost:3000` in your browser.

<img src="sc5.png" width="600" alt="env file setup"/>
<img width="505" height="364" alt="sc6" src="https://github.com/user-attachments/assets/4a0d351f-8014-49ce-a0db-910ff3d00858" />
<img width="895" height="286" alt="sc5" src="https://github.com/user-attachments/assets/dbd93e36-032c-4748-8195-389f8c74dfff" />
<img width="1078" height="920" alt="sc4" src="https://github.com/user-attachments/assets/48253654-1ed4-443c-9f86-c040800c466e" />
<img width="1660" height="1209" alt="sc3" src="https://github.com/user-attachments/assets/f9a61d02-960e-4ed6-b33b-0a99a73c6e35" />
<img width="1252" height="1203" alt="sc2" src="https://github.com/user-attachments/assets/989488ef-9e3f-4ef0-aa56-b995cb589753" />
<img width="1477" height="1210" alt="sc1" src="https://github.com/user-attachments/assets/de4abbce-96ab-41b7-ab13-02b56405aee4" />

