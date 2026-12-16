REALITY WARS DUEL - VERCEL STATIC DEPLOYMENT

This project is a standalone HTML game.

IMPORTANT:
- Keep index.html at the project root (not inside an extra nested folder).
- In Vercel > Project Settings > Build and Deployment:
  Framework Preset: Other
  Build Command: leave empty / override disabled
  Output Directory: leave empty / override disabled (or use . if Vercel requires a value)
  Root Directory: ./ (repository root, unless this folder is the app root)
- Commit/push these files and redeploy.

If the game uses camera access, open the deployed HTTPS URL and allow camera permission.
