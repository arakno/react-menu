# react-menu
Dynamic JSON generated menu using react

Here’s a direct solution for your coding exercise to implement a dynamic, expandable side menu as a React component. The component receives a menuConfig prop and must render menu items with proper expand/hide button logic, correctly named data-testid attributes, and true dynamic expansion (not just hidden with CSS).

## Setup

1. Install dependencies:
```bash
npm install
```

2. Run the development server:
```bash
npm run dev
```

3. Open your browser to `http://localhost:5173` to see the menu in action.

## Key Requirements Summary
menuConfig prop with nested menu data.

Each menu item in a div with data-testid="firstlevel-<lowercase-title>".

Each div shows the title, and if sub-items exist, a button:

Button: data-testid="button-<lowercase-title>", text toggles "expand"/"hide".

Clicking button toggles a <ul> with sub-items, only one open at a time.

<ul>: data-testid="ul-<lowercase-title>".

<li>: data-testid="li-<lowercase-title>-<lowercase-subitem>".

No button or list is rendered for items without sub-items.

No invisible elements in DOM; only dynamically added/removed.
