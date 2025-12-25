Firebase Hosting deploy instructions

1) Fix npm/PowerShell issue if needed (run in project folder):

```powershell
npm.cmd i
# or to allow scripts permanently for current user:
Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned -Force
```

2) Install Firebase CLI (one-time):

```powershell
npm i -g firebase-tools
```

3) Login and initialise hosting (run in project root):

```powershell
firebase login
firebase init hosting
# - Select your Firebase project
# - When asked for public directory, enter: dist
# - Configure as single-page app? Yes
```

4) Build and deploy:

```powershell
npm run build
firebase deploy --only hosting
```

Notes:
- The file `.firebaserc` contains a placeholder `YOUR_FIREBASE_PROJECT_ID`. Replace it with your project id or set it during `firebase init`.
- `firebase.json` is preconfigured to serve the Vite `dist` output and rewrite all routes to `index.html` for SPA routing.
