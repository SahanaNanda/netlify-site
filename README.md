# Medical Care site

A static site (no build step). The site lives in `public/`, and `netlify.toml` tells Netlify to publish that folder.

## Deploy with Git (recommended)
1. Create a new GitHub repository and push this folder to it:
   `git init && git add . && git commit -m "Medical Care site"`
   `git branch -M main && git remote add origin <your-repo-url> && git push -u origin main`
2. In Netlify choose Add new site, then Import an existing project, then pick the repository.
3. Leave the build command empty. The publish directory is read from `netlify.toml` (`public`). Click Deploy.
Every push to `main` now redeploys the site automatically.

## Deploy with the Netlify CLI
1. `npm install -g netlify-cli`
2. `netlify login`
3. `netlify init` (create and link a new site), then `netlify deploy --prod --dir=public`
   Or run `npm run deploy` after linking.

## Run locally
`npm run dev` (or open `public/index.html` in a browser).

## Notes
- The headers in `netlify.toml` include a Content-Security-Policy. It allows inline scripts and styles plus Google Fonts only. If you add other external scripts or images, extend that policy.
- This is a demo. Card, bank and UPI fields are validated in the browser and never sent anywhere.
