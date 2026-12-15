# SmartLeakage Dashboard

A responsive React + Vite prototype for an underground water pipeline leakage monitoring project.

## Run locally
1. Install Node.js (18+).
2. Extract this folder.
3. Run `npm install`
4. Run `npm run dev`
5. Open the local URL printed by Vite.

## Deploy to Vercel
1. Push the project folder to a GitHub repository.
2. In Vercel, choose **Add New → Project** and import that repository.
3. Framework preset: **Vite** (usually detected automatically).
4. Build command: `npm run build`
5. Output directory: `dist`
6. Click **Deploy**.

## Demo features
- Overview dashboard, simulated live flow and pressure charts.
- Pipeline illustration with three sensor nodes.
- Leak simulation button to raise a Zone B alert.
- Sensor status controls, alert history, CSV export and settings.
- Responsive desktop/mobile layout.

## Important limitations
This is a front-end demonstration. Readings are simulated in the browser. The login screen is a demo UI, not real authentication. Alert detection is simulated by the demo toggle, not a validated leak-detection algorithm. No cloud database is connected yet.

## Connect real hardware
Set `VITE_ESP32_API_URL` in your environment and implement polling in `src/App.jsx` to consume your ESP32 API. A production build should validate incoming data, authenticate device requests, and use HTTPS where possible.

## Add Supabase
The `.env.example` shows the required Vite environment variable names. Create a Supabase project, add the URL and anon key as Vercel environment variables, then implement Supabase Auth and database queries before storing real user or sensor data.
