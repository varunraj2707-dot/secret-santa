# 🎅 Office Secret Santa

A one-page Secret Santa game for the office. It has no install, no server and no login.

## How to play
1. **Dashboard:** add everyone's name (type and press Enter, or paste a list).
2. Press **🔀 Shuffle & Draw**. Nobody can get themselves.
3. Open the **Reveal** tab. Each person types **their own name**, presses **Enter**, and sees who they're Secret Santa for.
4. Press **🙈 Hide & next person** before handing over to the next colleague.

Organiser tools: view all pairs, download them as a CSV, reset reveals, or clear everything.

> Data is saved in the browser you use (localStorage), so run the game from one laptop or screen.

## Put it on GitHub Pages
1. Create a new repository on GitHub, for example `secret-santa`.
2. Upload `index.html` (and this README) to the repository. Use **Add file → Upload files**, then **Commit**.
3. Go to **Settings → Pages**. Under *Build and deployment*, choose **Deploy from a branch**, then **Branch: `main`** and folder **`/ (root)`**, and press **Save**.
4. After about a minute, your game is live at `https://<your-username>.github.io/secret-santa/`.

### Or use the command line
```bash
git init
git add index.html README.md
git commit -m "Add Secret Santa game"
git branch -M main
git remote add origin https://github.com/<your-username>/secret-santa.git
git push -u origin main
```
