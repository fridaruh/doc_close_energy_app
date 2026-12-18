# Documentation site

Documentation site built with [Mintlify](https://mintlify.com). Pages are written in MDX with YAML frontmatter, and the site is configured through `docs.json`.

> **Note:** This repository is currently based on the Mintlify starter kit. The content pages (`index.mdx`, `quickstart.mdx`) still contain placeholder text and are meant to be replaced with the project's own documentation.

## Tech stack

- [Mintlify](https://mintlify.com) — documentation platform and site generator
- MDX pages with YAML frontmatter
- `docs.json` — site configuration (theme, navigation, logo, navbar, footer)
- Mintlify CLI (`mint`) for local preview

## Repository structure

```
.
├── docs.json        # Site configuration: theme, colors, navigation, navbar, footer
├── index.mdx        # "Introduction" page
├── quickstart.mdx   # "Quickstart" page
├── favicon.svg      # Site favicon
├── logo/            # Logo assets
│   ├── light.svg    # Logo for light mode
│   └── dark.svg     # Logo for dark mode
├── .mintignore      # Files and directories Mintlify ignores
├── AGENTS.md        # Instructions for AI tools working on the docs
├── LICENSE          # MIT License
└── README.md
```

Navigation is defined in `docs.json`. The current navigation groups the `index` and `quickstart` pages under **Getting Started**. Add new pages by creating MDX files and referencing them in `docs.json`.

## Requirements

- [Node.js](https://nodejs.org) (required by the Mintlify CLI, installed via npm)
- Mintlify CLI (`mint`)

## Local development

Install the Mintlify CLI globally:

```bash
npm i -g mint
```

Run the development server from the root of the repository (the folder that contains `docs.json`):

```bash
mint dev
```

The local preview is served at `http://localhost:3000`.

If the CLI is out of date, update it:

```bash
mint update
```

> **Tip:** If a page returns a 404, make sure you are running the command from a folder that contains a valid `docs.json`.

## Editing content

- Edit or add pages as `.mdx` files with YAML frontmatter (for example, `title` and `description`).
- Register pages and arrange navigation in `docs.json`.
- Customize site name, branding, colors, logo, navbar, and footer in `docs.json`.
- See `AGENTS.md` for style preferences and conventions when working on the docs (including with AI tools).

## Publishing

Changes are deployed through Mintlify. Install the Mintlify GitHub app from your [Mintlify dashboard](https://dashboard.mintlify.com), connect it to this repository, and changes pushed to the default branch are deployed to production automatically.

## License

Released under the [MIT License](LICENSE).

## Resources

- [Mintlify documentation](https://mintlify.com/docs)
- [Mintlify components](https://mintlify.com/docs/components)
- [Mintlify settings](https://mintlify.com/docs/organize/settings)
