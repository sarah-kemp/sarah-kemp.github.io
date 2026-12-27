# Publishing this site

1. Install Quarto (https://quarto.org) and git. Unzip this folder somewhere outside OneDrive.
2. On GitHub, create a public, empty repository named YOURUSERNAME.github.io.
3. In a terminal, inside this folder (replace YOURUSERNAME):

       git init -b main
       git add .
       git commit -m "First version of site"
       git remote add origin https://github.com/YOURUSERNAME/YOURUSERNAME.github.io.git
       git push -u origin main
       quarto publish gh-pages

4. On GitHub: Settings > Pages > set the source branch to gh-pages.

To update: edit a .qmd file, preview with `quarto preview`, then commit, push and run `quarto publish gh-pages`.

Do not put your CV PDF in this folder as it is: it contains your address and referees' emails.
