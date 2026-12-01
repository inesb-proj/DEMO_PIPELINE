# Deployment Pipeline Demo

A simple static website to demonstrate **continuous deployment** from GitHub to Netlify. No npm, backend, or API keys required.

## Deploy to Netlify

1. Create a **public GitHub repository**.
2. Upload `index.html`, `style.css`, and `netlify.toml` to the repository root (not inside a nested folder).
3. On [Netlify](https://app.netlify.com/), choose **Add new project → Import an existing project → GitHub** and select the repository.
4. Set **Production branch** to `main`, leave **Build command** blank, and use **Publish directory** `.`.
5. Deploy the site and open its public `netlify.app` URL.

## Live demo: automatic deployment

1. Open `index.html` in GitHub or VS Code.
2. Change `<strong>1.0</strong>` to `<strong>2.0</strong>`.
3. Commit the change to `main` (in VS Code, `git add . && git commit -m "Release version 2" && git push origin main`).
4. Open **Netlify → Deploys** and watch the new deployment.
5. Refresh the website after it is published. The displayed version changes to **2.0**.

## Real error demonstration (optional)

After the first successful deployment, temporarily set Netlify's **Build command** to `npm run build` (this project has no `package.json`). Trigger a new deploy by pushing a small change, capture the actual failed build log, then **clear the build command** and deploy again. Keep the screenshot of your real failure for slide 3. Do not leave the broken setting enabled.

## Official sources

- https://docs.netlify.com/start/quickstarts/deploy-from-repository/
- https://docs.netlify.com/build/configure-builds/overview/
