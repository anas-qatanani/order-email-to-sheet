# Order email to spreadsheet

The public demo page: made-up order emails become rows in a sheet, all in the browser. A static page, no build. `README.md` says what it shows.

- `index.html`, `style.css`, `app.js`: the page. `emails.js`: the sample inbox. `extract.js`: the fixed rules that read an order.
- Run it: `python3 -m http.server` in this folder, then open the address it prints. Opening the file itself does not work: the page loads modules.
- After a change to `style.css` or `app.js`, raise its `?v=` number in `index.html`, or visitors keep the old file.
- The sample gives 7 orders, 13 rows and 3 skipped messages. When that changes, change `README.md` too.
- This repository is public: no client data, no private paths, no keys. Every name and email stays made up.
- Check it at phone and desktop width, in light and dark.
