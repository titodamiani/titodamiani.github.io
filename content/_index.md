---
# Leave the homepage title empty to use the site title
title: ''
date: 2022-10-24
type: landing

design:
  # Default section spacing
  spacing: '6rem'

sections:
  - block: resume-biography
    content:
      # Choose a user profile to display (a folder name within `content/authors/`)
      username: me
      text: ''
      headings:
        about: ' '
        education: ''
        interests: ''
    design:
      # Use the new Gradient Mesh which automatically adapts to the selected theme colors
      background:
        gradient_mesh:
          enable: true

      # Name heading sizing to accommodate long or short names
      name:
        size: md # Options: xs, sm, md, lg (default), xl

      # Avatar customization
      avatar:
        size: medium # Options: small (150px), medium (200px, default), large (320px), xl (400px), xxl (500px)
        shape: circle # Options: circle (default), square, rounded

  - block: markdown
    content:
      title: 'About'
      subtitle: ''
      text: |-
        I am a senior research scientist in the _[Biochemistry of Plant Specialized Metabolites](https://pluskal.group.uochb.cz/en)_ group at [IOCB Prague](https://www.uochb.cz/en), led by Tomáš Pluskal.

        My background is in analytical chemistry, computational metabolomics, and _de novo_ transcriptomics. I helped develop popular computational metabolomics software, including the [mzmine](https://mzio.io/mzmine-news/) software and the [MassQL](https://mwang87.github.io/MassQueryLanguage_Documentation/) language. I am co-leading the [Digital Botanical Gardens Initiative](https://www.dbgi.org/).
    design:
      columns: '1'

  # Experience timeline + CV download - visually merged with the About text
  # above via a CSS rule that removes the seam between the two sections.
  - block: resume-experience
    content:
      username: me
      button:
        text: Download CV
        url: uploads/resume.pdf

  - block: research-cards
    id: research
    content:
      title: Research
      text: |-
        My research applies omics approaches at scale to map the diversity of Nature's specialized metabolism, with a particular focus on plants. I study how this chemical diversity arises, evolves, and shapes interactions between organisms.
      subheading: Projects
      items:
        - name: DBGI
          url: https://www.dbgi.org/
          logo: dbgi-logo.png
          logo_bg: dark
          square: true
          description: An open science effort to sample, measure, and digitise the chemistry of living botanical garden collections.
        - name: MassQL
          url: https://mwang87.github.io/MassQueryLanguage_Documentation/
          logo: massql-logo.png
          description: A human-readable query language for finding patterns in mass spectrometry data.
        - name: mzmine
          url: https://mzmine.github.io/mzmine_documentation/index.html
          logo: mzmine-logo.png
          description: Open-source software for mass spectrometry data processing and annotation.
        - name: transXpress
          url: https://github.com/transXpress/transXpress
          logo: transxpress-logo.png
          description: Pipeline for de novo transcriptome assembly and annotation.

  - block: publications-panel
    id: publications
    content:
      title: Selected publications
      more_url: https://scholar.google.com/citations?hl=en&user=TVWuORkAAAAJ&view_op=list_works&sortby=pubdate

  - block: contact
    id: contact
    content:
      title: Contact
      text: If you are interested in my research or a collaboration, feel free to reach out!
      username: me
      email_user: tito.damiani
      email_domain: uochb.cas.cz
      address: "[IOCB Prague](https://www.uochb.cz/en), Flemingovo náměstí 542/2, Prague"
---
