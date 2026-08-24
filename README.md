# titodamiani.github.io

Source for [Tito Damiani's](https://titodamiani.github.io/) personal academic website.

## Stack

Built with [Hugo](https://gohugo.io/) and the [Hugo Blox](https://hugoblox.com/) `blox-tailwind`
theme, vendored under `_vendor/`. The design (fonts, colors, layout, custom sections) is a
project-level override on top of that theme:

- `assets/css/custom.css` — self-hosted fonts and all bespoke styling.
- `layouts/_partials/hbx/blocks/` — custom block partials (bio, experience timeline, research
  cards, publications, contact) that render the page.
- `data/authors/me.yaml` — bio, links, and the experience/education timeline.
- `data/themes/damiani.yaml` — color palette.
- `content/_index.md` — assembles the homepage from the blocks above.
- `content/publications/` — one Markdown file per publication (title, authors, DOI, etc.), read by
  the publications block, which also fetches live citation counts from the OpenAlex API at build
  time.

## Local development

```bash
hugo server
```

Then open `http://localhost:1313/`.

## Deployment

Pushes to `main` trigger `.github/workflows/deploy.yml`, which builds the site with Hugo and
publishes it to GitHub Pages.

## License

Site content © Tito Damiani. Built on the Hugo Blox Academic CV template (MIT).
