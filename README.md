# HTML/CSS Discord Mobile

This project is a mobile-only HTML and CSS exercise based on a Discord-inspired reference design provided during my web development course.

> Note: The goal was to recreate the layout as faithfully as possible using only the selectors and CSS properties covered in the lesson. For that reason, the project does not use Flexbox or Grid.

## Reference Design

<img src="assets/screenshot.png" alt="screenshot" width="375">

## Scope

- Static mobile landing page
- Built with plain HTML and CSS
- Course exercise focused on structure, selectors, spacing, typography, and visual styling
- Images and videos are stored in the `assets/` directory
- `index.html` contains the markup, and `styles.css` contains the styles
- No JavaScript or interactive elements were implemented as they were outside the scope of the exercise

## Implementation Notes

- The layout is intentionally constrained to a fixed mobile width because that was part of the exercise brief.
- Repeated colors, fonts, spacing, and border radii were moved to CSS custom properties to improve readability and consistency.
- `rem` is used as the default unit for spacing, typography, and component sizing; `%`, `em`, and `ch` are used only where they fit better semantically.
- The CTA elements were implemented as anchor tags because their actions are navigation/download actions rather than form actions.
- Decorative badge images are kept separate from the main content structure to keep the markup easier to read.

&nbsp;

---

&nbsp;

[**Go To Top &nbsp; ⬆️**](#htmlcss-discord-mobile)
