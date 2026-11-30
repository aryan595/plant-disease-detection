# Project Link: https://plant-disease-detection-teal-seven.vercel.app/
The Frontend will load quickly but please wait 10-15 mins for backend to startup from sleep because I have free version of Render services.

# AgriSense AI — Plant Disease Detection & Farmer Advisory Platform

AgriSense AI is a full-stack agricultural decision-support application for crop-leaf disease analysis. It combines an EfficientNet classifier, Grad-CAM visual explanations, severity estimation, localized treatment guidance, weather-aware spray advice, and a multilingual plant-health assistant.

The application is designed for farmers and agricultural advisors who need a clear, actionable interpretation of a crop-leaf image rather than only a predicted class label.

## Highlights

- Classifies **55 crop-health classes** from supported leaf images.
- Returns prediction confidence, top predictions, and safety messaging for low-confidence results.
- Produces **Grad-CAM** heatmaps to show the image areas that influenced the prediction.
- Estimates affected leaf area using HSV-based foliage and lesion analysis combined with model saliency.
- Provides localized disease, treatment, organic-control, crop-recovery, and PDF-report guidance.
- Includes weather and epidemic-risk forecasts, spray-window recommendations, chemical tank-mix compatibility, mandi rates, and Krishi Kendra contacts.
- Supports English, Hindi, Marathi, Bengali, Tamil, and Telugu in the web interface; the advisory chat service supports additional Indian languages.
- Includes responsive light and dark themes, image capture, text-to-speech advisory, and an AI plant-health chat assistant.

## Model evaluation

The balanced EfficientNet-B0 checkpoint was evaluated on **11,797 labeled test images** across 55 classes.

| Metric | Result |
| --- | ---: |
| Top-1 accuracy | 97.28% |
| Macro F1 score | 95.14% |
| Weighted F1 score | 97.27% |
| Top-3 accuracy | 99.78% |

The saved evaluation data is available in [`models/combined_balanced_test_report.json`](models/combined_balanced_test_report.json). These results describe the project test set and are not a guarantee of accuracy for every field photograph.

## Technology stack

| Area | Technologies |
| --- | --- |
| Frontend | React 19, Vite, CSS, React Markdown |
| Backend | Python, FastAPI, Uvicorn, Pydantic |
| ML and computer vision | PyTorch, Torchvision, EfficientNet, OpenCV, Pillow, NumPy |
| Explainability | Grad-CAM |
| Integrations | Open-Meteo, Groq-compatible chat API, optional Supabase |
| Deployment | Vercel frontend, Render/Docker-compatible FastAPI backend |

## Architecture

```text
Leaf image / camera
        |
        v
React + Vite interface
        |
        v
FastAPI API
        |
        +-- EfficientNet inference and crop-aware predictions
        +-- Grad-CAM heatmap and severity estimation
        +-- Treatment, weather, forecast, compatibility, and recovery services
        +-- Multilingual advisory chat and text-to-speech
```

## Repository layout

```text
plant-disease-detection/
├── app/                       # FastAPI routes, inference, Grad-CAM, chat services
├── agrisense/                 # Agronomy, weather, severity, treatment, and report modules
├── frontend/                  # React/Vite user interface
├── models/                    # Model checkpoints and saved evaluation reports
├── src/                       # Training, evaluation, and dataset utilities
├── requirements.txt           # Python dependencies
├── render.yaml                # Render backend service configuration
└── Dockerfile                 # Container deployment configuration
```

## Run locally

### Prerequisites

- Python 3.10 recommended
- Node.js 18 or later
- npm
- Git

### 1. Clone the repository

```bash
git clone https://github.com/aryan595/plant-disease-detection.git
cd plant-disease-detection
```

### 2. Start the FastAPI backend

Open a terminal in the project root:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
Copy-Item .env.example .env
python -m uvicorn app.main:app --reload --host 127.0.0.1 --port 8000
```

On macOS or Linux, activate the virtual environment with:

```bash
source .venv/bin/activate
```

The backend will be available at:

- API health check: <http://127.0.0.1:8000/health>
- Interactive API docs: <http://127.0.0.1:8000/docs>

### 3. Start the React frontend

Open a second terminal:

```powershell
cd frontend
npm install
npm run dev
```

Open <http://127.0.0.1:5173> in your browser.

During development, Vite automatically proxies API requests from the frontend to `http://127.0.0.1:8000`, so do not set `VITE_API_URL` for this local setup.

## Environment variables

Create a `.env` file in the project root from `.env.example`.

```env
# Optional: enables the hosted AI chat service.
GROQ_API_KEY=your_groq_api_key
GROQ_CHAT_MODEL=llama-3.3-70b-versatile

# Optional: restrict backend CORS in deployed environments.
CORS_ORIGINS=https://your-frontend-domain.vercel.app

# Optional: enables Grad-CAM in low-memory cloud environments when set to true.
ENABLE_GRADCAM=false
```

The app still provides core image analysis without `GROQ_API_KEY`; only the hosted chat service requires it. Weather data uses Open-Meteo and does not require an API key.

Optional Supabase configuration belongs in `frontend/.env`:

```env
VITE_SUPABASE_URL=https://your-project.supabase.co
VITE_SUPABASE_ANON_KEY=your_anon_key
```

## Production build

Build the frontend from the `frontend` directory:

```powershell
npm run build
```

This creates `frontend/dist`. When that directory exists, `app.main` serves the compiled React single-page application along with the FastAPI API. Start the backend normally:

```powershell
python -m uvicorn app.main:app --host 0.0.0.0 --port 8000
```

## Deployment

### Separate frontend and backend deployment

1. Deploy `frontend/` to Vercel as a Vite application.
2. Set `VITE_API_URL` in the Vercel project to the public FastAPI backend URL, for example `https://your-backend.onrender.com`.
3. Deploy the repository root to Render using [`render.yaml`](render.yaml), or use the included [`Dockerfile`](Dockerfile) on another container platform.
4. Set `GROQ_API_KEY` and an appropriate `CORS_ORIGINS` value in the backend service environment.

### Backend health check

After deployment, verify:

```text
https://your-backend-domain/health
https://your-backend-domain/docs
```

## Model evaluation

Run the saved balanced-model test evaluation after preparing the expected dataset splits:

```powershell
python src/evaluate_balanced_test.py
```

The script writes the test report, classification report, and confusion matrix to `models/`.

## Important usage note

AgriSense provides decision support, not a final agronomic diagnosis. Users should inspect uncertain results, follow product labels, and consult a qualified local agricultural extension officer before applying chemical treatments.

## License

This repository is provided for academic project use. Add a license file before distributing it for wider use.
