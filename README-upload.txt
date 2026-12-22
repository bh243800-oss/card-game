八张扑克 Firebase版 - GitHub Pages upload
========================================

Upload these files to the ROOT of your GitHub repository:
1. index.html        <- the Firebase version app file (rename the exported app .html to index.html)
2. .nojekyll         <- empty file, included in this zip
3. firestore.rules   <- NOT uploaded to GitHub; paste its content into Firebase Console > Firestore Database > Rules > Publish
4. README.md         <- optional

Do NOT upload the Meta AI version. It uses Meta records sync and will show Sync unavailable / 405 on GitHub Pages.

Firebase checklist before testing GitHub link:
- Firestore Database created
- Rules published from firestore.rules in this zip
- Authentication > Settings > Authorized domains: add yourname.github.io
- Firebase config inside index.html is filled (apiKey, authDomain, projectId)

GitHub: Settings > Pages > Deploy from branch > main / (root) > Save
