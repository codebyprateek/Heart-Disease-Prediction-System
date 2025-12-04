# Code Structure & Technical Documentation

This document outlines the technical implementation of the CardioScan AI System.

## 1. Application Architecture
The project is a React-based SPA tailored for medical data visualization and form processing.

### Directory Map
- `client/src/pages/`
    - `HeartHome.tsx`: Landing page with project context.
    - `HeartDashboard.tsx`: Medical analytics using Recharts.
    - `HeartPredictor.tsx`: Diagnostic interface.
- `client/src/lib/heartData.ts`: Static dataset and statistical constants.

## 2. Algorithm Implementation

### Prediction Engine (`HeartPredictor.tsx`)
The diagnosis logic is a client-side heuristic derived from the Random Forest feature importance.

**Scoring Logic:**
```typescript
let score = 0;

// 1. Chest Pain (Most significant)
// Type 4 (Asymptomatic) is highly correlated with disease
if (chestPainType === "4") score += 30; 

// 2. Exercise Indicators
if (exerciseAngina) score += 25;
if (stSlope === "2" || stSlope === "3") score += 25; // Flat/Down slope is bad

// 3. Vitals
if (maxHeartRate < 140) score += 15; // Inability to raise HR
if (oldpeak > 1.5) score += 15; // ST depression

// 4. Demographics
if (sex === "1") score += 10; // Male risk factor
if (age > 55) score += 10;

// Thresholding
const hasDisease = score > 50;
```

### Data Visualization (`HeartDashboard.tsx`)
- **Bar Charts:** Compare average Cholesterol and Max Heart Rate between Normal and Disease groups.
- **Pie Chart:** Visualizes the gender distribution of the patient cohort.

## 3. Data Structure
```typescript
export interface HeartPatient {
  id: number;
  age: number;
  sex: 0 | 1;
  chestPainType: 1 | 2 | 3 | 4;
  restingBP: number;
  cholesterol: number;
  target: 0 | 1;
  // ... other vitals
}
```

## 4. Future Implementation Plan
To deploy as a Clinical Decision Support System (CDSS):
1.  **Backend:** Python (Flask/FastAPI).
2.  **Model:** Train `RandomForestClassifier` or `XGBoost` on the processed dataset.
3.  **API:** `/predict` endpoint accepting patient JSON.
4.  **Security:** Ensure data encryption and HIPAA compliance.
