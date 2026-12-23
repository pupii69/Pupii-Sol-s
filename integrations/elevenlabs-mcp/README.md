# Pupii ElevenLabs MCP service

A standalone remote MCP service for generating speech with the configured ElevenLabs voice. It does not modify the Android app or the existing Pupii server.

## Deploy this service on Railway

This is a separate Railway service. Do not connect it to, replace, or change the existing Pupii server or Android app.

1. Make sure the standalone service code is in the GitHub branch you intend to deploy. The service lives in `integrations/elevenlabs-mcp/`. Merge the service PR before deploying from `main`, or select the service branch directly if you are intentionally testing an unmerged PR.
2. In Railway, create a **New Project** and choose **Deploy from GitHub Repo**. Connect GitHub if prompted, then select `pupii69/Pupii-Sol-s`.
3. Open the newly created service's **Settings → Build** and set the **Root Directory** to `/integrations/elevenlabs-mcp`. Railway should detect the `Dockerfile` in that directory. Do not set the root directory to the repository root.
4. Open the service's **Variables** tab and add the variables listed below. Enter secret values directly in Railway; do not send them in chat or commit them to GitHub.
5. Deploy the service. In **Settings → Networking**, generate a public domain. Railway provides HTTPS for its generated domain.
6. Once deployment is healthy, the MCP endpoint is `https://YOUR-RAILWAY-DOMAIN/mcp`. Keep the bearer token private; only give it to a client you trust.
7. Check the **Deploy Logs** if the deployment fails. Confirm the startup command runs `python server.py` and the app listens on Railway's `PORT` (the code defaults to 8000 when no PORT is supplied).

Railway references: [Deploy from GitHub](https://docs.railway.com/services), [Dockerfiles](https://docs.railway.com/builds/dockerfiles), [Service Variables](https://docs.railway.com/variables).

## Required Railway variables / secrets

| Variable | Value |
|---|---|
| `ELEVENLABS_API_KEY` | Your newly generated/rotated ElevenLabs API key (secret) |
| `MCP_ACCESS_TOKEN` | A separate long random password/token that you create (secret) |
| `ELEVENLABS_VOICE_ID` | `siAKe4zCXHlXZLImxDof` |
| `ELEVENLABS_MODEL_ID` | `eleven_multilingual_v2` |
| `MAX_TEXT_CHARS` | `5000` |
| `PORT` | Usually provided/configured by the host; use `8000` if Railway does not supply one |

After changing variables, apply Railway's staged changes and redeploy/restart the service so the process reads the new values.

## Security checklist

1. Revoke any API key that has been pasted into a chat, issue, commit, or other shared place.
2. Create a replacement ElevenLabs key with only the Text to Speech permission needed by this service.
3. Add the replacement key only in Railway's private Variables settings.
4. Create a different random value for `MCP_ACCESS_TOKEN`; do not reuse your ElevenLabs key.
5. Never send either secret back in ChatGPT or put it in `plugin.json`, source code, screenshots, or GitHub commits.

## Tool

- `speak(text)`: generates MP3 speech and returns a base64-encoded audio payload (`audio/mpeg`).

## Run locally

From this directory, create a Python virtual environment, install `requirements.txt`, copy `.env.example` to `.env`, fill the values locally, and run `python server.py`.

The local MCP endpoint is `http://localhost:8000/mcp`. Every MCP request must include `Authorization: Bearer <MCP_ACCESS_TOKEN>`. Deploy behind HTTPS; do not expose plain HTTP publicly.

## Client limitation

The tool returns an MP3 payload encoded as base64. Whether a client can play that audio inline depends on the MCP client; the service guarantees the generated audio data, not inline playback. ChatGPT custom remote MCP connections are not available on every plan/client.

## Local secrets

The `.env.example` file is only a template. For local testing, copy it to `.env`, replace the placeholders on your own computer, and never commit `.env`. The repository's `.gitignore` excludes it. Rotate any key previously pasted into chat before deployment.
