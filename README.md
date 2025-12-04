# Heart Disease Prediction System

## 📌 Project Overview
This project is a medical AI application designed to detect the presence of heart disease in patients based on clinical vitals. It serves as a preliminary diagnostic tool to assist healthcare professionals in risk assessment.

### 🚀 Objective
To build a binary classification system (`Target: 0 or 1`) that predicts heart disease using 11 features such as Chest Pain Type, Cholesterol levels, and Exercise Angina.

## 🛠 Tech Stack
- **Frontend:** React, TypeScript, Tailwind CSS
- **Visualization:** Recharts (Medical Analytics)
- **Logic:** Weighted Risk Scoring Algorithm (Client-side Prototype)
- **UI Library:** Shadcn/UI, Lucide Icons

## 📂 Project Structure
```
├── client/
│   ├── src/
│   │   ├── components/layout/  # Heart-specific layouts
│   │   ├── pages/              # Clinical Views
│   │   ├── lib/heartData.ts    # Mock dataset & statistics
│   │   └── App.tsx             # Routing
├── heart_disease_report/       # Full Documentation
└── README.md                   # This file
```

## 📊 Features
1.  **Health Analytics Dashboard:** Visualizes key correlations like Max Heart Rate vs. Disease and Chest Pain distribution.
2.  **Diagnosis AI:** Interactive form that processes patient data (BP, ECG, etc.) to output a disease probability score.
3.  **Risk Factors:** Highlights critical indicators like Asymptomatic Chest Pain and Exercise Angina.

## 🔧 Setup & Installation
1.  Clone the repository.
2.  Install dependencies:
    ```bash
    npm install
    ```
3.  Run the development server:
    ```bash
    npm run dev
    ```

## 📝 License
MIT License - For educational and research purposes only.
