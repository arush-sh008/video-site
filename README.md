# Video gallery

Static site. No build step.

## Add a video
1. Upload the .mp4 to `videos/` (GitHub: open the folder → Add file → Upload files).
2. Optional: upload a thumbnail .jpg to `posters/`.
3. Edit `index.html` and add one line to the `videos` list:
   `{ file: "my-video.mp4", title: "My video", poster: "my-video.jpg" },`
4. Commit. Render redeploys in a minute or two.

Each video's own link is `your-site.onrender.com/#title-in-lowercase-with-dashes`
(the Copy link button on the video page gives you this).

Use simple file names: lowercase, dashes, no spaces.
