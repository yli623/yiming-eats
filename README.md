# Yiming eats

Weekend cooking for busy weekdays: easy to medium recipes from around the world, sized for two, using ingredients from a regular grocery store.

The whole site is one static page, `index.html`. It needs no build step and no server; open it in a browser or serve it with GitHub Pages.

## Adding or changing recipes

Recipes live in the `R` array in the `<script>` at the bottom of `index.html`. Each recipe has a title, difficulty, time, cuisine, ingredients and steps, and `c` is the background colour behind its picture. `k` lists its recipe types for the filter buttons: `Appetizer`, `Entree`, `Side`, `Bread` or `Dessert`, and a recipe can have more than one. To add a new type, also add it to `types` in `F`. `cu` is the cuisine shown on the card, and the cuisine buttons match it. If that label isn't one of the buttons (such as `Californian`), set `cf` to the buttons it belongs under, such as `['American']`. To add a new cuisine button, add it to `cuisines` in `F`. To use a real photo, put it in `images/` and set `img` on the recipe. To show photos under the steps, set `ph` to `{step: ['images/file.jpg','description']}`, counting steps from 0. Without a photo, the card shows the drawing in the `art` object with the same `id`.

This repository is the main copy of the site. Edit `index.html`, commit to `main`, and GitHub Pages republishes the site within a minute or two.

The opening slider is the `S` array: one line per featured dish, with its recipe `id`, giant word, colours and floating ingredients (drawn in `B`).

## Event menus

`menus/index.html` is the catalog of event menus, at `/yiming-eats/menus/`. Each event has its own page in its own folder, named for its date as MM-DD-YY, such as `12-24-26/index.html`, and they all share `menus/menu.css`. To add an event, copy an existing event folder, name it for the event date (`12-31-26`), change the text, and add a line to the catalog. Event pages have no photos. When a dish has a recipe on the main page, link its name to `../#recipe-` plus the recipe's `id`, such as `../#recipe-burrata`; that link opens the recipe. `christmas-eve/` and `friends-dinner-2026/` only forward to the dated pages; keep them, because those links have been shared. The home page does not link to the catalog.

On the day of an event, the home page can carry a banner: the `<a class="tonight">` line right after `<body>`. Point it at the event page, and delete that one line when the event is over.

Every recipe popup has an icon next to the close button that opens the recipe in a new window. It goes to `/yiming-eats/?recipe=` plus the recipe's `id`, which shows that recipe as a page of its own. New recipes get this automatically.

Besides the home page, `index.html` has two more screens, both filled from `R`, so new recipes appear in them automatically. Recipes (`#browse`, or `#browse-` plus an `id`) shows the list beside the chosen recipe. Cook (`#cook-` plus an `id`) shows large steps beside an ingredient checklist. The current step and checked ingredients are kept until the page is closed or reloaded.

Set `wide:1` on a recipe to give it a double-width card in the full grid.
