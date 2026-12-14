# Gitata Mirror
A static local news website. No build step.

- Site details (name, phone, email, Facebook, top notice bar): js/data.js
- Stories: js/data.js (instructions at the bottom of that file)
- Photos: put files in the images/ folder, then add  img:"images/photo.jpg",cap:"Caption"  to the story
- Pages: index, category (also used for search), article, about, contact, 404
- When your site is live, set  url:"https://your-address"  in js/data.js so share links use it
- Deploy: push this folder to GitHub, then import the repository in Vercel
