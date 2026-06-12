# TreeCombo prototype

Interactive prototype for a reusable TreeCombo (hierarchical multi-select) pattern. It validates one shared tree-selection interaction against two scenarios:

- **Shipping destinations** — the source case for the "Where do you ship?" setup step: grouped regions, drill-in navigation, custom-rate split-outs, and "Anywhere else".
- **Product categories** — a reuse stress case: deep nesting, repeated labels, and search results that keep path context.

The lab wrapper also includes a product editor fit exploration and a narrow-width (mobile) check.

## Status

This is a behavior prototype, not production component code. It exists so reviewers can click through the intended interactions before the pattern is rebuilt as a production component. Known accessibility gaps and open questions are listed in [docs/](docs/).

The two scenario components currently duplicate tree logic on purpose — that was scaffolding for fast validation. The production direction is one generic tree-selection foundation plus scenario-specific adapters; see [docs/shipping-tree-combo-design.md](docs/shipping-tree-combo-design.md).

## Run it

```bash
npm install
npm run dev
```

Then open the printed local URL. The lab landing page switches between the shipping, product category, product editor, and mobile views.

## Structure

```
src/
  components/
    TreeComboLab.jsx              demo entry: switches between scenarios
    TreeCombo.jsx                 shipping scenario component
    ProductCategoryTreeCombo.jsx  product category scenario component
  data/
    countryTree.js                shipping region/country tree + helpers
    productCategoryTree.js        product category tree + helpers
docs/                             design notes and feedback questions
```
