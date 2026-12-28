# Order Up! | The Club Kitchen

A kitchen-themed event task manager for clubs. Tasks are **orders**, members are **chefs**, and completed tasks are **served**. Designed for the last-minute chaos of event preparation.

## Features

- Three stations: **To Do**, **In Progress**, and **Served**.
- Drag orders between stations on desktop, or use each card's station selector on touch screens.
- Create, edit, and delete orders with required title, chef, and valid deadline.
- Each ticket displays its chef, deadline, and priority (Rush / Normal / Low).
- Overdue tickets are highlighted.
- Search by title or chef, and filter by chef or priority.
- Live totals for all orders, pending orders, served orders, and per-chef workload.
- Browser `localStorage` saves changes across refreshes on the same device.
- Responsive layout for desktop and mobile.
- Weather check with loading and retry states. The task board works even when the weather API is unavailable.

## Run locally

No installation, API key, backend, or build step is needed.

1. Clone or download this repository.
2. Open `index.html` in a modern browser.
3. Start creating orders. Your changes are stored locally in that browser.

For a local development server, you can also run `python -m http.server 8000` in the repository directory, then visit `<scrubbed-url-domain>.

## Secret ingredient: Open-Meteo

**Problem solved:** Club organizers often forget to check rain risk when planning outdoor events. The weather panel lets them enter an event date and coordinates, then shows the maximum precipitation probability and expected precipitation amount. A high rain probability prompts the team to prepare an indoor backup.

API: [Open-Meteo Forecast API](https://<scrubbed-url-domain>/en/docs). No key required. Requests are made only when the user clicks **Check forecast**. A loading message appears while the request runs. If it fails, **Retry forecast** is shown. The rest of the app remains functional.

The date must be within the forecast's next 16 days. Default coordinates are for Lucknow, India, and can be changed. Forecasts are estimates, not guarantees.

## Screenshots / live demo

To view the project immediately, open `index.html` locally. A public hosted demo and screenshots have not yet been added. GitHub Pages can be enabled under **Settings → Pages → Deploy from a branch → main / (root)**. Once deployed, add the live URL and screenshots here.

## Technical notes

Built with plain HTML, CSS and JavaScript to keep the project lightweight and easy to review. Data is device-local and is **not synchronized** across members or browsers. No credentials or API keys are committed.

## Submission

Public repository: https://<scrubbed-url-domain>/srijanthakur8b-ui/order-up-kitchen

See [AI_USE.md](AI_USE.md) for AI assistance disclosure.
