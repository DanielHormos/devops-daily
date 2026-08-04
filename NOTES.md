# NOTES – Vecka 1 (Dag 1–7)

Mina lärdomar från första veckan av 30-dagars DevOps-resan.

## Dag 1 – Igång lokalt + GitHub
- Startade Flask-appen lokalt och såg den svara i webbläsaren.
- Pushade repot till GitHub.
- **Lärdom:** `git add` → `git commit` → `git push` är grundrytmen.

## Dag 2 – Branch + Pull Request
- Skapade en branch, ändrade hälsningstexten, öppnade och mergade en PR.
- **Lärdom:** man jobbar på en branch och slår ihop med `main` via en PR – inte direkt i main.

## Dag 3 – Tester med pytest
- Körde `pytest` och skrev ett eget nytt test som blev grönt.
- **Lärdom:** tester bevisar att koden gör det den ska, automatiskt.

## Dag 4 – Dockerfile + build
- Läste Dockerfile rad för rad: `FROM`, `WORKDIR`, `COPY`, `RUN`, `EXPOSE`, `CMD`.
- Byggde imagen med `docker build -t devops-daily .`
- **Lärdom:** Dockerfilen är ritningen för EN image.

## Dag 5 – docker run + testa endpoints
- Körde containern med `docker run -p 5000:5000 devops-daily`.
- Testade `/` och `/health`.
- **Lärdom:** i PowerShell är `curl` ett alias – använd `curl.exe` för riktiga curl.

## Dag 6 – docker compose (app + Prometheus + Grafana)
- Skapade `docker-compose.yml` och `prometheus.yml`.
- Körde `docker compose up` och nådde app (5000), Prometheus (9090) och Grafana (3000).
- **Lärdom:** compose-filen kör och kopplar ihop FLERA tjänster; Dockerfile bygger en enda.
- App-target står DOWN i Prometheus tills `/metrics` finns (dag 26) – normalt.

## Dag 7 – Repetition
- Skrev denna NOTES.md.

## Frågor / saker att kolla upp senare

## Viktigaste insikten denna vecka

