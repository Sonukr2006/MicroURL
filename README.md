# MicroURL

MicroURL is a browser based link management dashboard built with React and Vite. It lets you create and organize short link records, search and filter them, copy their short URLs, and export the list as a CSV file.

## Requirements

- Node.js 18 or newer
- npm (included with Node.js)

## Get started

1. Open a terminal in the project folder.
2. Install the dependencies from the lockfile:

   ```bash
   npm ci
   ```

3. Start the local development server:

   ```bash
   npm run dev
   ```

4. Open the local address printed in the terminal (Vite usually uses `http://localhost:5173`). Keep the terminal running while you use the app.

## Use the dashboard

1. On **Overview**, enter a complete destination URL beginning with `https://` or `http://`.
2. Optionally enter an alias made of 3–30 letters, numbers, or hyphens. Leave it blank to have an alias generated for you.
3. Select **Create short link**. Your saved links appear below the form.
4. Use **Copy** to copy a short URL. Open **My links** to search, filter by status, sort by creation date or clicks, and export the visible results to `links.csv`.
5. From **My links**, select **Create link** to set a title and optional expiry date. The link table also provides enable/disable and delete actions on smaller screens.
6. Use the moon/sun control in the header to switch the dashboard appearance.

## Available commands

| Command | Description |
| --- | --- |
| `npm run dev` | Start the Vite development server. |
| `npm run build` | Create the production site in `dist/`. |

After building, publish the contents of `dist/` with a static host. Configure the host to serve `index.html` for app routes such as `/dashboard/links`; the app uses client side routing.

## Project layout

```text
assests/logo.svg   Brand logo
src/main.jsx       App entry point and routes
src/pages.jsx      Dashboard pages and link forms
src/store.js       Link state, sample data, and browser persistence
src/index.css      App styles
index.html         HTML shell and favicon
vite.config.js     Vite configuration
```

## Data and link behavior

Link records are saved in this browser's local storage under the `shortly` key. They do not sync between browsers or devices. The starter dashboard includes sample links and sample click counts.

This project is currently a front end demo: creating a link saves a record in the browser, but it does not create a working redirect or track live clicks. The displayed short-link domain (`microurl.test`) is a placeholder. A backend service and a real domain are needed for shareable redirects and live analytics.
# MicroURL
