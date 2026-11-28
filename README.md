# Elmify

Elmify is Abdisamad Elmi Yusuf's personal toolkit of Claude Code skills, packaged as a plugin.

## Skills

| Skill | What it does |
| --- | --- |
| `company-profile` | Builds a print-quality A4 company profile PDF from a company's website, using real Unsplash/Pexels photos. |
| `copywriting` | Rules for writing and reviewing website, landing page and marketing copy. |
| `design-rules` | Rules for UI and visual design: typography, color, spacing, layout, components, motion. |
| `seo` | Rules for on-page website SEO: titles, meta descriptions, headings, slugs, alt text, schema. |

## Install

In Claude Code:

```
/plugin marketplace add abdisamadjoe/elmify
/plugin install elmify@elmify
```

## Add a new skill

1. Create `skills/<name>/SKILL.md`.
2. Start it with frontmatter:

   ```
   ---
   name: <name>
   description: Use when ... (one line saying when Claude should use it)
   ---
   ```

   `name` must match the folder name.
3. Add the skill to the table above.
4. Run `claude plugin validate .` before committing.

## License

MIT. See [LICENSE](LICENSE).
