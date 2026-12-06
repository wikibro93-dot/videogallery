# Video Gallery

A responsive video gallery web app — videos in rows and columns with scrolling, newest videos on top, and a search bar.

## What it does
- Featured player at the top (newest video)
- Searchable gallery: 3 columns on desktop, 2 on tablet, 1 on phone
- Newest videos always first, with category chips, sort, and grid/list view
- Prompt box: title, prompt, style, aspect and length — builds a copy-ready request for Muse and adds it to a request queue
- GitHub repo panel: paste the repo URL, choose public/private, set the videos folder and branch, live file-path preview like `public/videos/your-video.mp4`
- Pick a ready MP4 file and it appears at the top of the gallery instantly for that session

## How videos get on the site
This is the MentorLedger pattern: a finished `.mp4` file is placed in the repo and played on the site. The app itself does not generate video.

Muse cannot generate new videos in Pakistan — video generation is blocked for this account in its country/region, and Muse Video has no official public API yet. So:
- Use a ready `.mp4` made anywhere (phone recording, a friend in a supported country — US, Canada, Japan, Singapore, Mexico, Australia, UK — or Veo / Runway / Kling), or
- Use an external paid video API with your own API key.

To add a video, put the `.mp4` in `public/videos/` (or the folder shown in the app) and add its title, prompt and date to the gallery data. The starter videos in this build are clearly labelled samples — replace them with real MP4s.

## Run it
Open `index.html` in a browser, or deploy this repo on Vercel / GitHub Pages. It is a single self-contained static page.

## Repo
https://github.com/wikibro93-dot/videogallery.git
