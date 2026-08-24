# Minecraft Miner

This repository contains the complete **Minecraft Miner** game as one self-contained `index.html` file. It uses plain HTML, CSS, and vanilla JavaScript. There is no Node.js project, package manager, build command, framework, or separate assets folder required.

## Run locally

Open `index.html` directly in a modern browser, or serve this folder with any static file server. The game includes the scenic background, Minecraft-style splash quotes, responsive mobile sticky timer, mining grid, score, timer, diamonds, health, TNT detonation, game-over flow, and click audio.

## Upload to GitHub

Create a new empty GitHub repository. Upload `index.html` and this `README.md` to the repository root, then commit the files to the default branch. The important requirement is that `index.html` stays at the repository root.

## Deploy with Netlify

In Netlify, choose **Add new site → Import an existing project**, connect GitHub, and select this repository. Use these settings:

| Setting | Value |
|---|---|
| Build command | Leave empty |
| Publish directory | `.` |
| Base directory | Leave empty |
|

Click **Deploy site**. Because the game is already a complete static HTML file, Netlify does not need to install dependencies or run a build step.

You can also use Netlify Drop by dragging the repository folder or the single `index.html` file into the Netlify Drop area.

## Technical requirements

The game is self-contained and uses only HTML, CSS, and vanilla JavaScript. All visual assets and the click sound are embedded in `index.html` as data URLs, so no external runtime asset path is required. The only optional external requests are the Google Fonts links; the fallback fonts keep the game functional if those requests are unavailable.
