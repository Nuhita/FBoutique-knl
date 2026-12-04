# Aakruti Kurnool website

A static website project. `index.html` is the site entrypoint, and a dependency-free Node server is included for local previews.

## Run locally

Install [Node.js](https://nodejs.org/) if it is not already installed, then from this folder run:

```sh
npm start
```

Open [http://localhost:3000](http://localhost:3000). Press `Ctrl+C` in the terminal to stop the server. Edit `index.html` and refresh the browser to see changes.

## Deploy to Vercel

- Import this repository in Vercel.
- Set the framework preset to **Other**.
- Set the root directory to `.`.
- Leave the build command empty; the website has no build step or dependencies.
- Set the output directory to `.` if Vercel asks for one.
- Deploy the project root (the directory containing `index.html`).
