# UI/UX Universe — Interactive Design System Playground

A responsive, single-page UI/UX component library built with **HTML, CSS, and vanilla JavaScript**. Explore common interface patterns, compare visual styles, and interact with example components in one place.

## Preview

Open `ui-ux-universe.html` in a modern browser (Chrome, Edge, Firefox, or Safari). No installation, build tools, server, or API key is required.

## Features

The playground is organized into 13 sections:

1. **Design Foundations** — color palette, typography scale, spacing, and border radius.
2. **Buttons** — primary, secondary, outline, ghost, semantic, disabled, pill, size, and icon button examples.
3. **Cards** — feature, editorial, pricing, profile, statistics, and notification cards.
4. **Forms & Inputs** — text/email/password fields, textarea, select, checkbox, radio, switch, range, and date controls.
5. **Navigation** — tabs, breadcrumbs, filter chips, and pagination.
6. **Feedback & Status** — alerts, badges, toast notifications, and modal dialogs.
7. **Loading & Progress** — spinners, animated dots, skeleton loaders, progress bars, and empty states.
8. **Data Visualization** — bar chart, donut chart, and data table examples.
9. **Avatars & Media** — avatar sizes, avatar groups, and rating patterns.
10. **3D & Visual Effects** — rotating CSS 3D cube, glassmorphism, gradients, and floating card styling.
11. **Layout & Grid** — 12-column grid concept and spacing rhythm.
12. **Responsive Design** — mobile, tablet, and desktop layout previews.
13. **Accessibility** — contrast, visible keyboard focus, and accessible labels.

## Getting Started

### Option 1: Open directly

1. Download or clone this project.
2. Keep `README.md` and `ui-ux-universe.html` in the same folder.
3. Double-click `ui-ux-universe.html`.
4. The website opens in your default browser.

### Option 2: Run with VS Code Live Server

1. Open the project folder in Visual Studio Code.
2. Install the **Live Server** extension (if it is not already installed).
3. Right-click `ui-ux-universe.html`.
4. Select **Open with Live Server**.

## Project Structure

```text
ui-ux-universe/
├── README.md
└── ui-ux-universe.html
```

All styles and JavaScript are currently included inside the HTML file, so the project is easy to run and share.

## Built With

- **HTML5** — semantic page structure and interface elements.
- **CSS3** — responsive layouts, gradients, animations, transitions, glassmorphism, and 3D transforms.
- **Vanilla JavaScript** — tab switching, filter-chip selection, modal controls, toast messages, and keyboard interactions.

## Interactions to Try

- Use the sidebar to jump between component categories.
- Switch between the Overview, Activity, and Settings tabs.
- Select different filter chips.
- Open the modal and close it using Cancel, Confirm, the backdrop, or the `Escape` key.
- Trigger the sample toast notification.
- Try the form controls and button hover states.
- Resize the browser to see the responsive layout adapt.

## Customization

Open `ui-ux-universe.html` in your code editor:

- Update the CSS variables inside `:root` to change the theme colors.
- Edit component styles such as `.btn`, `.card`, `.badge`, and `.demo`.
- Add new examples inside the relevant `<section>`.
- Update the JavaScript near the bottom of the file to add interactions.

## Accessibility & Responsive Notes

The project includes semantic HTML controls, visible focus styling examples, accessible input labels, and responsive breakpoints. These are demonstration patterns, not a complete accessibility audit. Before production use, test keyboard navigation, screen-reader behavior, color contrast, reduced-motion preferences, and all interactive states.

## Current Scope

This is a **front-end design playground**, not a production-ready design-system package. It does not currently include a component framework, backend, user accounts, persistent settings, or a live code-copy panel. Some charts and device mockups are illustrative examples.

## Future Improvements

- Add light and dark theme switching.
- Add component search and category filters.
- Add copyable HTML/CSS snippets for each component.
- Add more variants and interaction states.
- Split the project into reusable components using React and Vite.
- Add design tokens export (CSS variables / JSON).
- Add reduced-motion and high-contrast modes.

## License

Add a license before redistributing or publishing this project. If you plan to make it public on GitHub, choose a license that matches how you want others to use the code.
