# Suivi de prod

A simple, clean production tracker in the spirit of Jira or Notion, packed into **a single HTML page**. No account, no server, nothing to install: open the page and track your tasks.

![List view](docs/apercu-liste.png)

![Board view, dark mode](docs/apercu-tableau.png)

## Features

- **Multiple projects**: each project has its own prefix and numbered tasks (`GAME-1`, `GAME-2`…).
- **Colour-coded statuses**: RTK, NEED REVIEW, WIP, TO DO, DONE, WILL NOT FIX, CANCELED. Each task has an animated outline in its status colour.
- **Custom statuses**: name, colour (palette or colour wheel), order, and how each one counts towards progress.
- **Combined filters**: status, category, stage, priority and search. Five sort orders: plan order, priority, status, recently updated, date added.
- **Two views**: a list, or a board with one column per status (click and drag to scroll with a mouse).
- **Quick add or full form**: type a name and press *Add*, or open *Create a task* to fill in every field first.
- **Creation date and history**: each task records when it was created (editable with a date picker) and keeps a log of its changes (title, status, category, stage, priority, notes, images), shown or hidden at the bottom of the task.
- **Images**: drag an image onto a task (in the list or the open task), paste it into the notes, or pick a file; the first one shows as a thumbnail.
- **Progress bar** for the whole project.
- **English or French**: the FR / EN button in the top bar switches the interface; it starts in your browser's language.
- **Light / dark mode** with the switch in the top-right corner.
- Built for phones as much as for desktop.

## Getting started

1. Download `index.html` and open it in your browser, or enable **GitHub Pages** on your fork (Settings → Pages → branch `main`, root folder) to get it at a web address.
2. Create your first project, then add tasks with the field at the top.
3. On iPhone or iPad: in Safari, Share → *Add to Home Screen* to open it like an app.

To see a filled-in example: open the page, click *Import a file* and pick [`docs/example.json`](docs/example.json).

## Where is my data?

Everything stays **in your browser** (localStorage for tasks, IndexedDB for images). Nothing is sent anywhere.

- Each browser and each device keeps its own copy.
- Clearing the site's data deletes your tasks, so use **Settings → Export all** from time to time.
- **Import** adds the tasks from an exported file to the ones already there. It is also the easiest way to hand a board to someone else.

The page loads React and its fonts from public CDNs (jsDelivr, Google Fonts), so it needs a connection the first time it loads.

## Customising

Everything lives in `index.html`:

- default statuses: `DEFAULT_STATUSES`;
- the palette offered for new statuses: `PALETTE`;
- interface colours: the CSS variables in the `:root` block at the top of the file;
- interface text: the `I18N` object (`fr` and `en`), where another language can be added.

## License

MIT, see [LICENSE](LICENSE).
