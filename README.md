# PES University Dating App

A shareable Flask dating web app for PES University students. Students create an account with an `@pes.edu` email, build a profile, swipe through other users, match on mutual likes, and chat with matches.

## Features

- `@pes.edu` email-only authentication
- User profiles with branch, bio, and interests
- Swipe-based discover flow
- Mutual-like match creation
- One-to-one chat for matched users
- Production-ready Render deployment files
- Public landing page for people who are not logged in yet

## Run Locally

1. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
2. Set a secret key for sessions:
   ```bash
   export SECRET_KEY="change-me"
   ```
3. Start the app:
   ```bash
   python app.py
   ```
4. Open `http://127.0.0.1:5000`.

The app creates `dating.db` automatically on first run. That local database is ignored by Git.

## Deploy and Share on Render

This repository includes `render.yaml`, `Procfile`, `runtime.txt`, and `requirements.txt`, so it can be deployed as a Render web service.

1. Push this repository to GitHub.
2. Open the Render Dashboard.
3. Click **New +** → **Blueprint**.
4. Select your GitHub repository.
5. Click **Apply** and wait for the build to finish.
6. Share the public URL Render gives you, for example:
   ```text
   https://pes-dating-app.onrender.com
   ```

## Notes

- Render's free filesystem is ephemeral, so the SQLite database can reset when the service is redeployed or restarted. For a serious launch, connect the app to a persistent database such as PostgreSQL.
- Keep `SECRET_KEY` private in production. Render's blueprint generates one automatically.
