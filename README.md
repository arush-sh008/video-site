# Video site

Static site: `index.html` + `video.mp4` + `poster.jpg`. No build step.

## Deploy
1. Push this folder to a new GitHub repo.
2. On Render: New → Static Site → pick the repo.
   - Build command: (leave empty)
   - Publish directory: `.`
3. After it's live, replace `YOUR-SITE` in the `og:` tags in `index.html` with your Render URL and push again, so link previews show the thumbnail.
