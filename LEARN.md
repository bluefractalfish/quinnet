# how this site works

A website is three kinds of file working together:

| kind | job | in this repo |
| ---- | --- | ------------ |
| **HTML** | *what is on the page*: words, links, pictures | every `index.html` |
| **CSS** | *how it looks*: colors, fonts, spacing | `css/ascii.css`, `css/fonts.css` |
| **JavaScript** | *what it does* | `assets/scripts/title.js`, only for the title on the home page |

This site is plain HTML: no build step, no templates, and only one small script. Each page is a file you
can open directly in a browser. `.nojekyll` tells GitHub Pages to just serve
the files as they are.

## anatomy of a page

Every page has the same bones (copy `oeuvre/index.html` to start a new one):

```html
<head>  ...the two stylesheets...  </head>
<body class="orange">                 <!-- orange = this page's accent color -->
  <main class="page">               <!-- the centered column -->
    <nav class="bar"> ...[ ../ ] link back... </nav>
    ...your content...
  </main>
</body>
```

Paths: `../css/ascii.css` means "go up one folder, then into css". A page two
folders deep (`oeuvre/photo/`) needs `../../css/ascii.css`.

## the building blocks (all defined in css/ascii.css)

| write this | you get |
| ---------- | ------- |
| `<a class="tag" href="..">name</a>` | a [ bracketed ] link |
| `<h2 class="heading">title</h2>` | `── title ─────────` |
| `<section class="box"><h2 class="box-title">t</h2>..</section>` | a box with a title |
| `<details class="box"><summary class="box-title">t</summary>..</details>` | a box that opens and closes |
| `<article class="item">` | resume entry, date on the right |
| `<figure class="photo">` | a photo with labels |
| `class="dim"` | quiet gray text |

## how the ascii works

`css/ascii.css` is meant to be read top to bottom. The two best tricks:

1. **Lines that fit any screen.** `.heading` and `.box` contain a string of `─`
   far too long for any screen, and `overflow: hidden` cuts it to fit.
2. **Sizes in `ch`.** `1ch` is the width of one character. In a monospace
   font a `2ch` margin is exactly two letters, so everything lines up.

## things to try (change one, save, reload)

- `css/ascii.css`, section 1: change `--orange`.
- In `index.html` change `class="orange"` to `red`, `yellow` or `green`.
- Narrow your browser window and watch it rearrange (that's the `@media` rule).

## looking at it on your computer

```
python3 -m http.server
```

then open http://localhost:8000.

## sister site

`fractal.fish` uses the same `ascii.css`. This copy has two extra sections
(resume, writing) at the bottom.

## the home page

The home page is a black page with the name `qu.in.net` in the upper corner and the links `resume/` and
`fractal.fish/` in the lower corner, like the main page of fractal.fish, with a slowly changing white blob
(a lava lamp) sitting over the name.

- **The links** are the `<nav class="bottom">` in `index.html`. Add a link by adding another
  `<a class="ink" href="...">name</a>` line. `class="ink"` makes `assets/scripts/ink.js` draw the word as
  sticky "wet ink" letters (the same as the ENTER button on fractal.fish): the letters bridge into each
  other a little, and spread apart when the mouse is over the word. The size of the words is
  `.home .bottom a` in section 13 of `css/ascii.css`. The stickiness is `INK_STICK_REST` and
  `INK_STICK_HOVER` at the top of `ink.js`.
- **The name** is drawn by `assets/scripts/title.js`. Each letter is a small drawing (not typed text)
  that keeps changing to a new font and a new capital or small case. Where letters touch, a blur
  filter (written in `index.html`) joins them like ink while the letters themselves stay sharp. If
  JavaScript is off, the plain text stays.
- **The lava lamp** is drawn by `assets/scripts/lava.js` onto the `<canvas id="lava">` in `index.html`.
  A few soft blobs circle the middle of the name and melt into one shape. Its edge is a real vector
  outline (smooth curves, found with a trick called "marching squares"), drawn at the full resolution
  of your screen, so it is always razor sharp. Where it crosses the white letters, the letters turn
  black (`mix-blend-mode: difference`, section 13), so you can always read them.
  Move the mouse and the glob leans towards it. Click and a drop breaks off. Press and drag and the glob
  follows the mouse like taffy.
  The same `lava.js` file is used by fractal.fish. Two optional notes on the `<canvas id="lava">` tag tell it what
  to do: `data-over="title-word"` says which element the glob sits over (leave it out for the middle of the page),
  and `data-scale="1.5"` makes the glob half as big again. Try changing them in `index.html`.
- **Things to try** (change one, save, reload):
  - `lava.js`: `ROAM = 2` stretches the blob much more, `SPEED = 3` makes it move faster, `BLOBS = 3`
    makes it simpler, `LARGEST = 0.16` makes it bigger, `OUTLINE_ONLY = true` draws just a thin line
    instead of a solid glob.
  - `title.js`: `STICK_RADIUS = 0` turns the melting off, `0.08` makes it much stickier. `GAP = -0.05`
    squeezes the letters into each other. `SLOWEST = 6000` makes the letters change much more slowly.
    `WORD` can be any word made of the letters q u i n e t and the dot (other letters need their
    drawings made first).
  - the size of the name is `font-size` under `.home .top h1` in `css/ascii.css`.
