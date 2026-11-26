# Deployment guide

This portfolio is a Flask app. The included code defaults to localhost only. For a public deployment, use a Python host and a production WSGI server.


## Before deployment

- Confirm the profile details, project status, and external links in `portfolio.py`.
- Add the desired profile photo under `static/` if you want to replace the embedded fallback.
- Update `PROFILE["site_url"]` with the final public URL.
- Install dependencies with `pip install -r requirements.txt`.

## Production server (example: Gunicorn)

On a Linux-based host:

```bash
pip install -r requirements.txt
gunicorn --bind 0.0.0.0:8000 portfolio:app
```

Configure the hosting provider to route its public web traffic to the Gunicorn process/port according to its instructions. If the provider expects a start command, the command above is a starting point.

## Security and production reminders

- Do not expose Flask's development server as the public production server.
- Keep debug mode disabled in production.
- Configure HTTPS through the host or reverse proxy.
- If adding forms, authentication, or admin features, implement validation, CSRF protection, and secure session configuration before deployment.
- Check that the host supports Python and the chosen WSGI process.

## Local network access (optional)

To allow devices on the same Wi-Fi network to access your running local portfolio, set the host environment variable to `0.0.0.0` before starting it. Only do this on a trusted network:


### Windows PowerShell

```powershell
$env:PORTFOLIO_HOST="0.0.0.0"
python portfolio.py
```

### Linux / Android terminal

```bash
PORTFOLIO_HOST=0.0.0.0 python portfolio.py
```

Then use the host computer's local IP address and port 5000 from another device. This is for local-network testing, not a substitute for production deployment.
