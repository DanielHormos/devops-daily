# devops-daily

En liten Flask-app som jag använder för att lära mig DevOps under 30 dagar.

## Kör appen lokalt

```bash
pip install -r requirements.txt
python app.py
```

Öppna sedan http://localhost:5000 i webbläsaren.

## Endpoints

- `/` – hälsning
- `/health` – status-koll (returnerar `{"status": "ok"}`)
