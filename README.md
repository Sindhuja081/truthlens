# TruthLens
TruthLens is a Docker-based fact-checking and trust analysis application that evaluates text, URLs, and images for credibility. It includes a Python backend API, Redis caching, a web interface, and a Chrome extension for real-time browser analysis.

## Tech Stack

- Python (FastAPI)
- Redis
- Docker and Docker Compose
- JavaScript (Chrome Extension)

## Running the Application

Start backend and Redis:

```bash
docker-compose up -d backend redis
```

Backend runs at:
http://localhost:8000

To run the full stack:

```bash
docker-compose up -d
```

Frontend:
http://localhost:8080  
Backend:
http://localhost:8000

To load the Chrome extension:
- Open chrome://extensions
- Enable Developer Mode
- Click "Load unpacked"
- Select the chrome-extension folder

## Author

Sindhuja Vadla  
https://github.com/Sindhuja081/truthlens