# GitHub Pages Routing Notes

This site now uses hash-based routing so GitHub Pages can serve it as a static site without any SPA 404 redirect hacks.

Summary:
- Routing is hash-based (URLs look like `/#/about`).
- The previous 404 redirect script was removed because it caused infinite `?` growth on refresh.
- Refreshing any route should now keep the URL stable.

If this site moves off GitHub Pages to a host that supports server-side routing:
1. Switch back to browser-based routing (e.g., `BrowserRouter`).
2. Remove hash routing assumptions in URLs.
3. Configure the server to serve `index.html` for all routes.
