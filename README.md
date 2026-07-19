# AbhiFinance: Advanced Expense Tracker with Budget Insights

AbhiFinance is a modern, responsive, and aesthetically stunning full-stack financial control center. It helps users manage their incomes and expenses, tracks category budgets with visual alerts, manages savings goal milestones, and leverages Google Gemini AI to analyze spending trends and offer personalized wealth advice.

##  Key Features

- **Double Database Flow**: 
  - **Firebase Cloud Mode**: Real-time sync with Firebase Authentication and Cloud Firestore.
  - **Local Demo Mode**: Functions instantly out of the box using `localStorage` without requiring any cloud configuration.
- **Dynamic Dashboard**: animated metric cards showing Net Assets, Monthly Income, Expenses, Savings, and Budget ratios.
- **Budget Monitor**: Set overall monthly limits and individual category allotments. Bars dynamically glow red on exceeding thresholds and trigger toast alarms.
- **Ledger Statement**: Full transaction table with details, advanced date ranges, amount sorting, and descriptions.
- **Export Capabilities**:
  - Export transactions to **CSV** (using PapaParse).
  - Download highly stylized financial statements as **PDF** reports (using jsPDF) including aggregates and breakdowns.
- **Interactive Analytics**: Dynamic visual charts using Recharts:
  - Income vs Expenses (Side-by-side Bar chart)
  - Expense Category Share (Doughnut chart with center details)
  - Expense Progression (Smooth Area chart)
  - Savings Growth (Chronological line chart)
- **Gemini AI Financial Coach**:
  - Consult Gemini (`gemini-1.5-flash`) on category leaks and saving optimization.
  - Generates comprehensive monthly audits and spots expense anomalies.
- **Savings Goals Tracker**: Define financial milestones with interactive deposits and celebration canvas-confetti rewards on completion.
- **Visual Design**: Sleek dark/light toggling theme, radial blur visual decoration panels, glassmorphic layout wrappers, and micro-interaction animations.

---

##  Tech Stack

- **Frontend**: React (Vite), React Router, Tailwind CSS v4, Recharts, Framer Motion, React Hook Form
- **Backend (Cloud Mode)**: Firebase Authentication, Firebase Firestore
- **Libraries**: PapaParse (CSV), jsPDF (PDF), canvas-confetti, react-hot-toast (notifications), `@google/generative-ai`

---

## 📦 Setup & Installation

### 1. Prerequisites
Ensure you have [Node.js](https://nodejs.org/) installed.

### 2. Install Dependencies
Clone or download the project folder, navigate into the directory, and run:
```bash
npm install
```

### 3. Running the Dev Server
To start the hot-reloading development server locally:
```bash
npm run dev
```
Open [http://localhost:5173](http://localhost:5173) in your browser.

---

## ⚙️ Configuration (Firebase & Gemini AI)

To transition from local **Demo Mode** to **Cloud Sync Mode**, create a `.env` file at the root of the project (you can copy `.env.example`) and fill in your Firebase settings:

```env
#
```

> [!NOTE]
> If these environment keys are left blank, the app will gracefully run in **Demo Mode**, saving all data locally. 
> You can also supply your Gemini API key directly inside the app's **Settings** screen (which is stored safely in your browser).

---


