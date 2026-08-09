BA 390 iPhone / Web Quiz App

WHAT THIS PACKAGE IS
This is the web-hosted version of the 200-question BA 390 quiz app.
It is designed to run in Safari on iPhone and in Chrome/Edge/Safari on a computer.
The 200-question bank is built directly into index.html, so no separate question-bank file is required.

FILES TO UPLOAD TO GITHUB
- index.html
- manifest.webmanifest
- service-worker.js
- icon-192.png
- icon-512.png
- apple-touch-icon.png

QUICKEST GITHUB PAGES SETUP
1. Go to github.com and sign in or create a free account.
2. Click the + button at the upper-right and choose "New repository."
3. Repository name: ba390-quiz
4. Choose Public.
5. Click "Create repository."
6. On the new repository page, choose "uploading an existing file."
7. Upload ALL SIX files listed above.
8. Click "Commit changes."
9. Open the repository's Settings tab.
10. In the left menu, choose Pages.
11. Under "Build and deployment":
    - Source: Deploy from a branch
    - Branch: main
    - Folder: / (root)
12. Click Save.
13. GitHub will create a web address for the quiz. It normally looks like:
    https://YOUR-GITHUB-USERNAME.github.io/ba390-quiz/
14. Open that address in Safari on the iPhone.

ADD IT TO THE IPHONE HOME SCREEN
1. Open the quiz's GitHub Pages address in Safari.
2. Tap the Share button.
3. Tap "Add to Home Screen."
4. Name it "BA 390 Quiz" and tap Add.

IMPORTANT
- Open the GitHub Pages WEB ADDRESS in Safari. Do not open index.html directly from the iPhone Files app.
- Safari/browser storage is used for quiz progress and bank-coverage tracking.
- The service worker lets the hosted quiz keep working offline after it has been opened successfully at least once.
- If you later replace index.html with an updated version, Safari may briefly show the older cached version. Reloading the page or closing/reopening the home-screen app normally refreshes it.
