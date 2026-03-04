> For Mintlify product knowledge (components, configuration, writing standards),
> install the Mintlify skill: `npx skills add https://mintlify.com/docs`

# OrderMonk Documentation

## About this project

- This is the documentation site for [OrderMonk](https://ordermonk.com), an e-commerce management SaaS platform
- Built on [Mintlify](https://mintlify.com)
- Pages are MDX files with YAML frontmatter
- Configuration lives in `docs.json`
- Run `mint dev` to preview locally
- Run `mint broken-links` to check links

## Terminology

- Use "**marketplace**" for Amazon, eBay (not "platform" or "channel")
- Use "**store**" for WooCommerce, Shopify
- Use "**platform**" as the generic term for any integration
- Use "**SKU**" consistently (not "product ID" or "item number")
- Use "**sync**" not "synchronize"
- Use "**PPC**" when referring to advertising campaigns
- Use "**the Brain**" (capitalized) when referring to the AI suggestion engine

## Style preferences

- Use active voice and second person ("you")
- Keep sentences concise — one idea per sentence
- Use sentence case for headings
- Bold for UI elements: Click **Settings**
- Code formatting for file names, commands, paths, and code references
- Use step-by-step format for procedural content

## Content boundaries

- Document all user-facing features
- Don't document internal admin tools or infrastructure
- Don't expose internal API implementation details beyond what's in the public API
- Keep pricing information on the marketing site, not in docs
