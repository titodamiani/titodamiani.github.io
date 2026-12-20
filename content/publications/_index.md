---
title: Publications
cms_exclude: true

# This section is a data source for the homepage Publications panel only.
# It is not independently browsable - the navbar scrolls to an in-page anchor
# instead, and "See all publications" links out to Google Scholar. Cascade
# pushes the same "no public route" rule down to every entry. `list` is left
# at its default ("always") so the pages stay queryable via site.RegularPages
# for the homepage panel - only `render` is disabled.
build:
  render: never
cascade:
  build:
    render: never
---
