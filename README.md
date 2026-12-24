# Slidetree Extension For Quarto

A collapsible, movable slide menu for reveal.js presentations rendered with Quarto.

- Level-1 (`#`) headings fold the level-2 (`##`) slides under them.
- The section of the current slide opens automatically.
- A switch button on the slide moves the menu to the other side and opens it there, handy on large touch screens. The choice is remembered in the browser.

## Demo

**[Try the live demo](https://www.thinkermahmud.com/slidetree/)** ([source](example.qmd)).

The demo is `index.html`, rendered from `example.qmd`. After changing the extension, run `quarto render example.qmd` and commit the result.

## Installing

```bash
quarto add mahmudstat/slidetree
```

## Updating

```bash
quarto update mahmudstat/slidetree
```

This pulls the latest version and overwrites your local `_extensions/mahmudstat/slidetree` folder. Then render your `qmd` files again.

## Using

```yaml
format:
  revealjs: default
revealjs-plugins:
  - slidetree
```

To open the menu on the right by default:

```yaml
format:
  revealjs:
    menu:
      side: right
```

## Colours

The menu takes its background, text, link and heading colours from the slides, so it follows any reveal.js theme or custom CSS. To override them, redefine any of these:

```css
.reveal, .slide-menu-wrapper {
  --st-bg: #0a0f1e;
  --st-text: #c3cbe3;
  --st-accent: #00e5ff;
  --st-head: #a855f7;
}
```
