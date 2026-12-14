# Labelwise (installable web app, Gemini version)

Photo-scan an ingredients list and get green, yellow and red flags based on your allergies,
foods to avoid, eating goals and family medical history.

## What you need
1. A Gemini API key: https://aistudio.google.com > Get API key > Create API key (free tier).
2. A free Vercel account: https://vercel.com
3. A free GitHub account: https://github.com

## Deploy
1. Create a new GitHub repository and upload everything in this folder
   (api/, public/, vercel.json, package.json, README.md).
2. In Vercel: Add New > Project > import that repository. Leave build settings as they are.
3. Before clicking Deploy, open Environment Variables and add:
   - GEMINI_API_KEY = your key from AI Studio
   - ACCESS_CODE = a passcode you choose (stops strangers using your key)
4. Click Deploy. Vercel shows your address, like https://labelwise-yourname.vercel.app

## Install on your Android phone
1. Open your Vercel address in Chrome.
2. Tap the three-dot menu > Add to Home screen > Install.
3. Open Labelwise from your home screen. The first scan asks for your access code.

## Troubleshooting
- "The server isn't set up yet": GEMINI_API_KEY is missing. Add it in Vercel > Settings > Environment Variables, then Deployments > Redeploy.
- Scans fail with a generic error: open Vercel > your project > Logs to see Google's message.
  If it says the model was not found, add an environment variable MODEL with a current Gemini Flash
  model name from AI Studio, then redeploy.
- "Too many checks": you hit the free daily or per-minute limit. Wait and retry.
- Labelwise is a guide, not medical advice.
