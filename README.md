# Fly.io docs

The documentation published at https://docs.fly.io

## The format changed on 23 September 2026

These docs moved from Sitepress to Mintlify. If you have a branch, a fork or an
open pull request from before that date, it targets a tree that no longer exists
here.

What changed:

- Pages are MDX (`.mdx`) rather than `.html.md` and `.html.markerb`, and there
  are no ERB partials.
- Navigation lives in `docs.json` rather than in partials.
- Internal links drop the `/docs` prefix, so `/docs/postgres/` is now
  `/postgres`, and the `+external` suffix on outside links is gone.
- Redirects go in the `redirects` array in `docs.json`.

Rewriting a page as MDX is usually quicker than rebasing. Find the equivalent
`.mdx` file, apply your change there, and open a fresh pull request. If yours was
closed during the migration, the diff is still on it.

## Contributing

Edit the `.mdx` file and open a pull request. Each pull request gets a preview
of the whole site at `fly-io-<branch>.mintlify.site`, and Mintlify posts the
link as a comment. Vale checks the changed files and reports style issues, but
doesn't block the pull request.

To report a problem instead, open an issue with one of the templates, for
content or for the docs site.

[AGENTS.md](AGENTS.md) has the rest: how pages are laid out, which pages are
generated and shouldn't be edited, and how to preview and check links locally.

## Links

Link to the canonical URL. The other form still loads, but it costs a redirect.

| From | To | Form |
| --- | --- | --- |
| A docs page | Another docs page | Relative, no `/docs` prefix, no trailing slash: `/postgres` |
| A docs page | A Sprites page | Relative: `/sprites/quickstart`, never `docs.sprites.dev` |
| A docs page | A fly.io page | Absolute, with a trailing slash: `https://fly.io/pricing/` |
| fly.io | A docs page | Absolute, no trailing slash: `https://docs.fly.io/postgres` |

## Sprites documentation lives elsewhere

Pages under `/sprites` are built from
[superfly/sprites-docs](https://github.com/superfly/sprites-docs). Open pull
requests for those there.

## The old site

`fly.io/docs/*` redirects to `docs.fly.io/*`, preserving the path. The Sitepress
source remains in this repository's history.
