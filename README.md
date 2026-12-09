# Holy Grail Mockup

A responsive **Holy Grail** web layout mockup built using **HTML5** and **CSS Grid** as part of [The Odin Project](https://www.theodinproject.com/) Intermediate HTML & CSS curriculum.

## Preview

![Holy Grail Mockup Desktop Preview](./screenshot/holygrail-desktop.png)

## Layout & Features

* **Explicit CSS Grid Tracks & Lines:** Structured the main container into a multi-row, multi-column grid with explicit line placement (`grid-column` and `grid-row`) for the header, sidebar, navigation bar, article section, and footer.
* **Responsive Cards Without Media Queries:** Used `repeat(auto-fit, minmax(240px, 1fr))` and flexible `fr` / `minmax()` tracks so article cards adapt smoothly across screen widths.
* **Nested Grids & Spacing:** Applied inner grids for header links, navigation items, and sidebar cards (`.photo` and `.side-content`) using `gap` and `padding` for balanced spacing.
* **Base Typography & Styling:** Configured root font sizing, a cross-platform system UI font stack, custom section colors, and clean card surfaces.

## Built With

* HTML5
* CSS3 (CSS Grid)

## Acknowledgments

* Layout exercise inspired by [The Odin Project](https://www.theodinproject.com/).
* Grid inspection and debugging done with Chrome DevTools.