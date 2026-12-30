# besttires.com

Website for Waltham Auto & Tire. Plain HTML, no build step.

The website is in `public/`. Every push to `main` publishes that folder.

## Preview

    python -m http.server 8000 --directory public

Then open http://localhost:8000

## File names

Upper and lower case matter on web servers: `zeus1.jpg` and `zeus1.JPG` are different files.
