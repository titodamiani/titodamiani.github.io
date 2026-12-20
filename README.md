# titodamiani.github.io

Source for [Tito Damiani's](https://titodamiani.com/) personal academic website.

## Stack

The site uses [Hugo](https://gohugo.io/) and the [Hugo Blox](https://hugoblox.com/) `blox-tailwind`
theme. The theme is vendored under `_vendor/`. The design (fonts, colors, layout, custom sections)
is a project-level override on top of that theme:

- `assets/css/custom.css`: self-hosted fonts and all custom styling.
- `layouts/_partials/hbx/blocks/`: custom block partials (bio, experience timeline, research
  cards, publications, contact) that render the page.
- `data/authors/me.yaml`: bio, links, and the experience/education timeline.
- `data/supporters.yaml`: funder logos in the footer.
- `data/themes/damiani.yaml`: color palette.
- `content/_index.md`: the homepage, assembled from the blocks above.
- `content/publications/`: one Markdown file per publication (title, authors, DOI, etc.). The
  publications block reads these files. At build time it also gets citation counts from the
  OpenAlex API.

## Local development

Install Hugo extended at the version in `hugoblox.yaml` and Node 22 or newer. Hugo runs the
Tailwind CLI under Node's `--permission` flag, which Node 20 does not have. Install the Tailwind
CLI with `npm ci`. Use npm, not pnpm: Hugo needs `node_modules/.bin/tailwindcss` to be a link
to the JS file, and pnpm writes a shell wrapper there. Then run:

```bash
hugo server
```

Open `http://localhost:1313/`.

## Deployment

A push to `main` starts `.github/workflows/deploy.yml`. It builds the site with the Hugo version
in `hugoblox.yaml` and publishes it to GitHub Pages.

## License

Site content © Tito Damiani. Built on the Hugo Blox Academic CV template (MIT).
