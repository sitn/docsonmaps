# Getting started

Create `src/.env.development`:

```env
VITE_API_URL=https://sitn.ne.ch/apps_prepub/health
```
Then

```
npm i
npm start
```

### Run the image locally

```powershell
docker compose build
docker run --rm -p 5021:8080 -e VITE_API_URL=https://sitn.ne.ch/apps_prepub/health ne2harbor.ne.ch/sgrf/sitn-medecins:latest
```

Then open http://localhost:5021/

## Deploy

Don't forget to add to `version.html` what you've done.

Start by building and pushing:

```powershell
$env:TAG="1.0.<replace with version>";
docker compose build
docker compose push
```

Then update tag version in the Helm Chart and sync.
