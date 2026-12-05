# Raaman Associates – static site

Plain HTML/CSS, no build step.

## Host on GitHub Pages
1. Create a new GitHub repo and upload everything in this folder (index.html at the repo root).
2. Repo > Settings > Pages > Source: "Deploy from a branch", Branch: main, folder: / (root). Save.
3. Site goes live at https://<username>.github.io/<repo>/
4. Custom domain (optional): add a file named CNAME containing raamanassociates.com, and point the domain's DNS to GitHub Pages.

Notes: images are linked from the original site (raamanassociates.com/wp-content/uploads/...). Download them into /assets and update the src paths if you plan to shut the old WordPress site down.
Forms use mailto: because GitHub Pages has no server. For real submissions use Formspree/Web3Forms.
