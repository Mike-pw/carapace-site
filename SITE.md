# About this site

A site for a local bike repair shop: what they do (`/services/`), and where they are and how to reach them (`/visit/`).

- **Placeholders.** The owner asked for placeholder copy and will supply the facts. Every missing fact is in `[square brackets]`, in `content/*.mdoc` and in `name` and `footer` in `content/site.json`. Search for `[` to find them. Don't invent answers.
- **Not confirmed by the owner:** the list of repairs on the home page and `/services/`. It is a typical list, not theirs.
- When the phone number and email arrive, make them links (`tel:` and `mailto:`).
- Green is our choice, not a brand colour. `content/bike.svg` is a drawing made for this site and uses the same green.
- **Previews.** Cloudflare has a separate build command for branches other than main, under Settings, Builds, Previews Base. It must be `npm run build`. If it is empty, the preview fails with "assets.directory does not exist" while the live site still builds.
