# Global Facility Map — Content Editor

Lets the team update copy and translations for the facilities map and download the updated files for the development team.

## Using it
1. Open the editor link. The status under the title should be green and say **Live published copy**, which means you're editing what is on the site now.
2. Choose a file from **File**: English, a language, or **Headings, labels & contact**.
3. Pick a site or section on the left and edit. Changed fields turn red. Edits save in your browser as you type.
4. When finished, click **Download all changes**. You get one zip with every edited CSV plus `CHANGES.txt`, a list of each field that changed (was / now).
5. Send the zip to the development team. Once they publish it, your edits clear from **Unsent edits** on their own.

Notes
- Edits are saved per browser. Finish and download on the same computer and browser.
- Keep placeholders such as {city}, {n}, {total} and {tab} exactly as written.
- HubSpot form fields are edited in HubSpot, not here.

## For the development team
- Unzip and replace the matching files at the root of the `facilities-map` repo. No code changes are needed.
- The editor reads files from `https://bhayes-mx.github.io/facilities-map/`. If the map moves, change `SOURCES` near the top of the script in `index.html`.
- The CSVs in this repo are a fallback only, used if the live site can't be reached (amber status).

## Hosting
Put every file in this folder in a GitHub repo and turn on GitHub Pages (Settings → Pages → deploy from the main branch, root folder). Share the Pages URL with the team.
