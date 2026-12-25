# Page Turner — Open Library Book Finder

**Live page:** PUBLISH THIS REPOSITORY WITH GITHUB PAGES, THEN ADD THE URL HERE.

![Page Turner book search interface](screenshot.png)

A responsive book finder that searches the free Open Library catalogue and presents book covers, titles, authors and first publication years.

## Features

- Search by book title, author or subject using Open Library's public Search API.
- Uses `fetch()` with `async`/`await` and requests only `key`, `title`, `author_name`, `first_publish_year` and `cover_i` fields.
- Displays responsive book cards with cover images from the Open Library Covers API.
- Sort results by relevance, newest publication year, oldest publication year or title.
- Filter the current results by a minimum and maximum publication year without making another API request.
- Shows a loading message, a clear no-results message, readable error messages and a Try again action.
- Cancels an older request when a new search starts, avoiding stale results.
- Search terms are kept in the URL (`?q=...`) so a search can be refreshed or shared.
- Includes demo modes (`?demo`, `?demo=slow`, `?demo=fail`) for testing without relying on the live API.
- Uses semantic HTML, accessible labels, status announcements, lazy-loaded covers and safe `textContent` rendering for API data.

## Run locally

Node.js 20 or newer is needed for the included local server and automated checks. No npm packages are required.

1. Open this folder in a terminal.
2. Run `node serve.mjs`.
3. Visit `http://localhost:8080`.
4. Try a search such as `The Hobbit`, `Ursula Le Guin` or `ocean`.
5. Add `?demo` to the address to use sample data offline. Use `?demo=slow` to see loading and `?demo=fail` to see the error state.

## Checks and manual testing

Run the supplied checks with:

```bash
node check.mjs
```

All 21 supplied checks pass. Manual test suggestions:

- Search for a known title and confirm the cover, title, author and year appear.
- Search for an unlikely phrase and confirm the empty-results message.
- Try `?demo=slow` and `?demo=fail` to inspect loading and failure handling.
- Change sort order and year limits to confirm the visible cards update without another search.
- Start a second search while the first is running to confirm the older request is cancelled.

## What I learned

I learned how to build a query string with `URLSearchParams`, request only the fields a page needs, and use `fetch()` with `async`/`await` to handle API responses. I also practised handling loading, empty and error states, cancelling outdated requests with `AbortController`, and sorting and filtering data in the browser without repeating the API call.

## Publish with GitHub Pages

1. Create a public GitHub repository and upload the contents of this project folder to the repository root (keep `index.html` at the root).
2. Open **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select the `main` branch and `/ (root)`, then save.
5. Wait for the deployment and add the resulting `https://YOUR-USERNAME.github.io/REPOSITORY-NAME/` address to the Live page line at the top of this README.
6. Open both the repository and live page in a private/incognito window before submitting.
