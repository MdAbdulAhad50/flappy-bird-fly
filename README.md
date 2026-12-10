# Flappy Bird UI update

This update adds:
- A visible **PLAY** button and **PLAY AGAIN** button.
- A **POLES CROSSED** counter that counts each pipe pair passed.
- A progress bar that fills for each pipe and cycles every 10 pipes.
- A best-score display.

## Update the existing GitHub repository

Extract this ZIP, then upload/replace these files in the repository root:
- `index.html`
- `style.css`
- `game-ui.js`
- `game.c`
- `README.md`

Also replace `.github/workflows/deploy.yml` with the included workflow file.

Keep the files in the root of your repository (do not put them inside another folder). Commit the changes to `main`. GitHub Actions will rebuild and deploy the game.

The workflow expects `game.c`, `index.html`, `style.css`, and `game-ui.js` in the repository root.
