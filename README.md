# Yiming eats

Weekend cooking for busy weekdays: easy to medium recipes from around the world, sized for two, using ingredients from a regular grocery store.

The whole site is one static page, `index.html`. It needs no build step and no server; open it in a browser or serve it with GitHub Pages.

## Adding or changing recipes

Recipes live in the `R` array in the `<script>` at the bottom of `index.html`. Each recipe has a title, difficulty, time, cuisine, ingredients and steps, and `c` is the background colour behind its picture. `k` lists its recipe types for the filter buttons: `Appetizer`, `Entree`, `Side`, `Bread` or `Dessert`, and a recipe can have more than one. To add a new type, also add it to `types` in `F`. To use a real photo, put it in `images/` and set `img` on the recipe. Without a photo, the card shows the drawing in the `art` object with the same `id`.

This repository is the main copy of the site. Edit `index.html`, commit to `main`, and GitHub Pages republishes the site within a minute or two.

The opening slider is the `S` array: one line per featured dish, with its recipe `id`, giant word, colours and floating ingredients (drawn in `B`).

`christmas-eve/index.html` is a separate menu page, shared by link at `/yiming-eats/christmas-eve/`. The main page links to it from the green strip at the top (`.tonight` in `index.html`); delete that line to remove the link, and change `116px` in `.hero` back to `68px`.
