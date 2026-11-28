# Ali Hamza Portfolio

Personal portfolio site for Ali Hamza, an AI/ML student exploring AI, cloud systems, and embedded computing.

## Run locally

```bash
python3 -m http.server 4173 --directory dist
```

Open `http://localhost:4173` in a browser.

## Deployment

The `deploy/` folder contains the systemd services used to run the static site and Cloudflare Quick Tunnel on an Oracle VM. The resume PDF is intentionally excluded from this repository because it includes personal contact information.
