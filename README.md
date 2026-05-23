# NoteScout AI (Multi-Source Notes Dashboard)

This repository contains a React frontend and a Node.js/Express backend that work together to:
- Aggregate structured note data from multiple banks (BMO, Scotiabank, TD).
- Cache and normalize those sources server-side.
- Use Gemini to categorize notes and generate analytics insights.

The backend also acts as a proxy for Google Cloud Vertex AI calls.

This project is intended for demonstration and prototyping purposes only.
It is not intended for use in a production environment.

## Prerequisites

To run this application locally, you need:

*   **Google Cloud SDK / gcloud CLI**: Follow the instructions to install the SDK.
*   **gcloud Initialization**:
    *   Initialize the gcloud CLI:
        ```bash
        gcloud init
        ```
    *   Authenticate for Application Default Credentials (needed to call Google Cloud APIs):
        ```bash
        gcloud auth application-default login
        ```

*   **Node.js and npm**: Ensure you have Node.js and its package manager, `npm`, installed on your machine.

## Project Structure

The project is organized into two main directories:

*   `frontend/`: Contains the Frontend application code.
*   `backend/`: Contains the Node.js/Express server code to proxy Google Cloud API calls.

## Data Sources & Caching

The backend fetches and caches data from:
- **BMO**: HTML + AJAX source, cached as `bmo-cache.json`.
- **Scotiabank**: API source, cached as `scotia-cache.json`.
- **TD**: API source, cached as `td-cache.json`.

Each cache includes:
- `notes` (normalized to the app schema)
- `lastFetchedAt`
- `categoryBySecurity` (persisted AI categories)

Cache files are intentionally kept local and ignored by git.

### Backend Endpoints

BMO
- `GET /api/bmo-notes`
- `GET /api/bmo-notes/status`
- `POST /api/bmo-notes/categories`

Scotiabank
- `GET /api/scotia-notes`
- `GET /api/scotia-notes/status`
- `POST /api/scotia-notes/categories`

TD
- `GET /api/td-notes`
- `GET /api/td-notes/status`
- `POST /api/td-notes/categories`

## Backend Environment Variables

Create `backend/.env.local` from `backend/.env.example` before running the backend.

The main variables are:
*   `API_BACKEND_PORT`: The port the backend API server listens on (e.g., `5000`).
*   `API_PAYLOAD_MAX_SIZE`: The maximum size of the request payload accepted by the backend server (e.g., `5mb`).
*   `GOOGLE_CLOUD_LOCATION`: The Google Cloud region associated with your project.
*   `GOOGLE_CLOUD_PROJECT`: Your Google Cloud Project ID.

Optional data-source controls:
*   `BMO_FETCH_INTERVAL_MS`, `BMO_NOTES_URL`
*   `SCOTIA_FETCH_INTERVAL_MS`, `SCOTIA_NOTES_URL`, `SCOTIA_PAGE_SIZE`
*   `TD_FETCH_INTERVAL_MS`, `TD_NOTES_URL`

Cache file locations (optional):
*   `BMO_CACHE_FILE`, `SCOTIA_CACHE_FILE`, `TD_CACHE_FILE`

## API Keys & Auth

### Google Cloud (Vertex AI / Gemini)
The app uses Gemini via Vertex AI. You need:

1. **Google Cloud project** with Vertex AI enabled.
2. **Application Default Credentials (ADC)**:
   ```bash
   gcloud auth application-default login
   ```
3. **Backend environment variables** in `backend/.env.local`:
   - `GOOGLE_CLOUD_PROJECT`
   - `GOOGLE_CLOUD_LOCATION`

The frontend does not need its own Gemini API key. Browser requests are intercepted and proxied through the backend, which uses your local Google Cloud credentials instead.

## Installation and Running the App

To install dependencies and run the app locally, execute the following command:

```bash
npm install && npm run dev
```

Then copy `backend/.env.example` to `backend/.env.local` and fill in your project values.

## Sharing Safely

Before publishing or sharing this code:
- Do not commit `backend/.env.local` or any `.env*` file with real values.
- Do not commit local ADC files, service-account JSON files, or certificate/key files.
- Do not commit local cache snapshots like `bmo-cache.json`, `scotia-cache.json`, or `td-cache.json`.

## Analytics & Insights

The Analytics tab provides:
- Category trend movers (complete-month comparison).
- Issuance and category timelines.
- Return distribution (when data is available).
- Gemini-generated Key Insights summarizing trends.
