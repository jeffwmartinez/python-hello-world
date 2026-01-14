# Azure for Startups - Flask Hello World

A simple Flask application ready for Azure App Service deployment.

## Local Development

### Prerequisites
- Python 3.8 or higher
- pip

### Setup

1. Create a virtual environment:
```bash
python -m venv venv
```

2. Activate the virtual environment:
   - Windows: `venv\Scripts\activate`
   - Linux/Mac: `source venv/bin/activate`

3. Install dependencies:
```bash
pip install -r requirements.txt
```

4. Run the application:
```bash
python app.py
```

5. Open your browser and navigate to: `http://localhost:8000`

## Azure App Service Deployment

This application is configured to run on Azure App Service. Azure will automatically:
- Detect the Python application
- Install dependencies from `requirements.txt`
- Start the Flask application using Gunicorn

### Deployment Options
- Deploy via GitHub Actions
- Deploy using Azure CLI
- Deploy from VS Code Azure extension
- Deploy using Azure Portal

## Project Structure
```
azure-for-startups/
├── app.py              # Main Flask application
├── requirements.txt    # Python dependencies
├── templates/          # HTML templates
│   └── index.html     # Home page template
├── .gitignore         # Git ignore rules
└── README.md          # This file
```

## Health Check
The application includes a health check endpoint at `/health` for monitoring purposes.
