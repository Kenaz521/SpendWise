[README.md](https://github.com/user-attachments/files/26884104/README.md)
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
