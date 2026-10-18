# Troubleshooting

## The live site still shows old itinerary data

1. Confirm the GitHub commit succeeded.
2. Open `trip-data.js` on GitHub and verify the new text is there.
3. Refresh the live GitHub Pages site.
4. Fully close and reopen the installed PWA.
5. If that device has local edits, use **Reset itinerary to GitHub version**.

## The page is blank after editing `trip-data.js`

This usually means a punctuation error.

Check the last change for:

- missing comma
- missing quote
- missing closing brace `}`
- missing closing bracket `]`

Compare the edited line with the lines above and below it.

## GitHub Pages did not update

Check:

- the change was committed to the branch used by GitHub Pages
- the repository's **Settings → Pages** still points to the correct branch/folder
- there is no failed deployment under the repository's **Actions** tab

## App works in browser but not installed PWA

The installed version may have cached files.

Try:

1. close and reopen the app
2. refresh while online
3. if needed, remove and reinstall the PWA

For v7, data-only changes to `trip-data.js` should refresh more easily than full app-code changes.

## Need to roll back

GitHub keeps the commit history.

Open the repository's commit history, find the last good version, and revert or restore the affected file.
