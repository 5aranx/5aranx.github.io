# 5aranx’s developer portfolio

An animated wall of code opens into a Neovim-inspired editor where visitors can browse projects, work history, and GitHub activity. Use j and k to move, Enter to open a selection, and :theme to switch colors.

Visit the portfolio · Jump to the editor

## Run locally

The portfolio uses static HTML, CSS, and JavaScript. To preview the checked-in site, run these commands with Git and Python 3 installed.

`git clone https://github.com/5aranx/5aranx.github.io.git
cd 5aranx.github.io
python3 serve.py`

Open the local homepage for the intro or the local editor to browse the portfolio directly.

## Update portfolio content

Edit portfolio.config.json to change the bio, links, work history, projects, or talks. For a project screenshot, place the image in site/shots/ and reference it as shots/filename.png in the config.

From the repository root, run the data generator with Node.js to apply the changes.

`node scripts/build-data.mjs`

To also refresh repositories, language statistics, and the contribution calendar, sign in to the GitHub CLI and run the generator with GitHub fetching enabled.

`gh auth login
node scripts/build-data.mjs --fetch-github`

Preview the result locally and commit the updated config and generated files together. GitHub Pages can serve the repository root directly.

## License

See the repository license for usage terms.
