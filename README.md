# TrainingCloud Hub

A responsive React + Vite training institute management dashboard.

## Included screens
- Overview dashboard with enrollment chart, KPIs and recent activity
- Student directory with search, registration form and CSV export
- Course catalogue cards
- Trainers, batches, attendance and payments workspace placeholders
- Responsive sidebar and mobile layout

## Run locally (Windows PowerShell or terminal)

```powershell
npm install
npm run dev
```

Open the local URL printed by Vite (usually http://localhost:5173).

## Build

```powershell
npm run build
```

## Build and run with Docker

```powershell
docker build -t trainingcloud-hub:v1 .
docker run -d --name trainingcloud-hub -p 8080:80 trainingcloud-hub:v1
```

Open http://localhost:8080.

## Important
This is a frontend starter project. Student records are held in browser memory and reset when the page reloads. The trainers, batches, attendance and payments screens are starter placeholders. Connect a backend/API and database before using it for real student or payment data.
