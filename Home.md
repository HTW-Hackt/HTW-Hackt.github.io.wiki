Welcome to the HTW-Hackt.github.io wiki!

# Maintaining

The Jekyll workflow is an automated process that builds and deploys your Jekyll website whenever you push changes to the repository. GitHub Pages uses Jekyll to automatically transform Markdown files, HTML, and other assets into a static website, which can then be served directly from the repository. So basically maintenance free (;

However we **appreciate everyone how wants to maintain this website with content**.
If you want to publish a blogpost or something else about a CTF we did, an event or your research or projects please reach out to the @admin Team on our [discord](https://discord.gg/qeaqg8Sb86).

blogpsts must be in .md Format and contain the following frontmatter:

```yaml
---
layout: blogpost
title: <Your Title>
author: <Your Name or Pseudonym>
date: <Your Date of publishing>
description: <Your Teaser Text/Summary>
---
```

## Developing

To become part of the WebDev team please reach out via our @WebDev Team on our [discord](https://discord.gg/qeaqg8Sb86).

If you want to work on existing issues or implement new features please use a dedicated branch.
The branch name should be set according to the feature you want to implement or issue you want to fix.

## Local Testing

To test your local content you can use a quick hack and host just static files via `python3 -m http.server`.



