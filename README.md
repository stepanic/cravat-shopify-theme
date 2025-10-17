# Cravat Shopify Theme

Open-source Shopify theme based on Dawn 15.4.0, customized for modern e-commerce needs.

## About

Cravat is a custom Shopify theme built on top of Shopify's flagship Dawn theme. This theme is fully open-source and maintained as a public repository.

**Base:** Dawn v15.4.0
**Author:** Stepanic
**License:** MIT

## Prerequisites

- Node.js v18+ and npm
- Shopify CLI 3.x
- A Shopify Partner account with a Development Store

## Development Setup

### 1. Clone the repository

```bash
git clone https://github.com/stepanic/cravat-shopify-theme.git
cd cravat-shopify-theme
```

### 2. Configure your development store

Create a `.shopify.yml` file in the root directory:

```yaml
store: your-store.myshopify.com
```

**Note:** This file is gitignored for security reasons.

### 3. Start development server

```bash
shopify theme dev
```

This will:
- Upload your theme to your development store
- Start a local development server with hot reload
- Open your browser with a preview URL

### 4. Push theme to your store

To upload the theme without starting the dev server:

```bash
shopify theme push
```

## Project Structure

```
cravat-shopify-theme/
├── assets/          # CSS, JS, images, and fonts
├── config/          # Theme settings and configuration
├── layout/          # Layout templates (theme.liquid, etc.)
├── locales/         # Translation files
├── sections/        # Reusable theme sections
├── snippets/        # Reusable code snippets
├── templates/       # Page templates
└── .shopify.yml     # Store configuration (gitignored)
```

## Useful Commands

```bash
# Start development server with hot reload
shopify theme dev

# Push theme to store
shopify theme push

# Pull theme from store
shopify theme pull

# Check theme for errors
shopify theme check

# View available themes on your store
shopify theme list

# Share a preview of your theme
shopify theme share
```

## Syncing with Dawn Updates

This theme maintains an upstream connection to the original Dawn theme:

```bash
# Fetch latest changes from Dawn
git fetch upstream

# View changes
git log HEAD..upstream/main

# Merge Dawn updates (careful with conflicts)
git merge upstream/main
```

## Developer Tools

### Shopify CLI

[Shopify CLI](https://github.com/Shopify/shopify-cli) helps you build Shopify themes faster and is used to automate and enhance your local development workflow.

### Theme Check

We recommend using [Theme Check](https://github.com/shopify/theme-check) to validate and lint your Shopify themes:

```bash
shopify theme check
```

### VS Code Extensions

- [Shopify Liquid](https://marketplace.visualstudio.com/items?itemName=Shopify.theme-check-vscode) - Theme Check for VS Code
- Syntax highlighting and IntelliSense for Liquid

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## Resources

- [Shopify Theme Development Documentation](https://shopify.dev/docs/themes)
- [Dawn Theme Repository](https://github.com/Shopify/dawn)
- [Shopify CLI Documentation](https://shopify.dev/docs/themes/tools/cli)
- [Liquid Template Language](https://shopify.dev/docs/api/liquid)
- [Online Store 2.0 Features](https://www.shopify.com/partners/blog/shopify-online-store)

## License

This project is open source and available under the MIT License.

Copyright (c) 2021-present Shopify Inc. (Dawn base theme)
Copyright (c) 2025-present Stepanic (Cravat customizations)

---

**Repository:** https://github.com/stepanic/cravat-shopify-theme
