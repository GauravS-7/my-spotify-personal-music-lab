# My Spotify — Personal Music Lab V2

A local-first music catalogue and vibe-discovery prototype built from your Spotify exports.

## Run on Windows
1. Extract this folder.
2. Double-click `start.bat`.
3. Your browser opens `http://localhost:8000`.
4. To stop the server, return to the terminal and press `Ctrl+C`.

If Python is not on PATH, open PowerShell in this folder and run:
```powershell
py -m http.server 8000
```
Then open `http://localhost:8000`.

## V2 features
- V1 overview, music catalogue, playlists and manual playlist builder retained.
- Vibe Lab: choose a reference song or one of the reference playlists.
- First-pass recommendations use playlist co-membership, listening history and available AcousticBrainz metadata.
- Fits / Maybe / Doesn't fit feedback is stored in this browser using localStorage.
- Recommendations can be added to Playlist Builder and exported as CSV or Spotify URIs.

## Recommendation limitations
This is an explainable baseline, not a trained audio-emotion model. It does not yet have reliable audio embeddings or full acoustic feature coverage. A track's presence in a reference playlist is treated as evidence of context, not proof of emotional similarity. Feedback improves ranking locally.

Reference mapping caveat: the account export does not preserve the original Spotify playlist IDs. The old #102 and #8 references both map to an exported playlist named `My playlist #8`; this mapping is ambiguous and should be verified by you before treating them as separate training references.

## Git workflow
This project is a Git repository. Recommended workflow:
```powershell
git status
git add .
git commit -m "Describe your change"
```
To connect it to a private GitHub repository (one-time setup):
```powershell
git remote add origin https://github.com/YOUR-USERNAME/my-spotify-personal-lab.git
git branch -M main
git push -u origin main
```
After that, for each update:
```powershell
git pull
# make/test changes
git add .
git commit -m "Describe your change"
git push
```
Create a **private** GitHub repository because this project contains personal listening history. Do not commit Spotify passwords, access tokens, or private credentials.

## Data
The database and CSV files in this folder were built from your exported Spotify data. They remain local. No Spotify login or external API is required.
