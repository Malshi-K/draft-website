# Simple HTML Site

Static site for Netlify deployment.

## Deploy to Netlify (GitHub)
1. Push this folder to your GitHub repo (e.g., `Malshi-K/draft-website`).
2. Go to https://app.netlify.com/ → Add new site → Import an existing project.
3. Choose GitHub and select your repo.
4. Build settings:
   - Build command: (leave empty)
   - Publish directory: `.`
5. Click Deploy. Netlify will build and give you a live URL.

## Optional: Deploy via CLI
- Install Node.js, then Netlify CLI:
  ```powershell
  npm i -g netlify-cli
  netlify login
  netlify init
  # Choose: Create & configure a new site, Team, and set Publish directory to .
  netlify deploy --prod
  ```

## Notes
- The entry file is `index.html` (required for default route).
- `netlify.toml` sets the publish directory to the project root.
