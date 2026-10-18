# Deploying Updates

## For a simple itinerary / flight / ticket update

1. Edit `trip-data.js` on GitHub.
2. Commit the change to the main branch.
3. Wait around a minute for GitHub Pages to republish.
4. Open the live web app.
5. Refresh once.

In v7, `trip-data.js` is fetched fresh while online, so you normally **do not need to change the service-worker version** for data-only updates.

## When uploading a completely new app version

If you receive a new ZIP version of the app:

1. Unzip it on your computer.
2. Open your GitHub repository.
3. Choose **Add file → Upload files**.
4. Upload the files from inside the ZIP.
5. Allow matching filenames to replace the existing files.
6. Commit the changes.
7. Wait for GitHub Pages to redeploy.
8. Refresh the live site.

## If the installed PWA still shows old content

Try these in order:

1. Refresh the web app.
2. Fully close the installed app and reopen it.
3. Open **More → Edit trip → Reset itinerary to GitHub version** if local edits are overriding GitHub.
4. If necessary, open the site in a normal browser tab and hard refresh.

## Suggested commit messages

Examples:

- `Update EPCOT park day`
- `Update United flight times`
- `Add Kennedy transport note`
- `Correct trip dates`
