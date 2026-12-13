# xinminlabs.com

A Jekyll site. The sources live in `source/`, the generated site is written to
`build/`.

## Develop

```
bundle install
bundle exec jekyll serve --livereload
```

Open http://localhost:4000.

## Build

```
bundle exec jekyll build
```

## Deploy

The site is hosted on **Cloudflare Pages** and deployed manually from this
machine (no CI).

Log in once, either interactively:

```
npx wrangler login
```

or with an API token (better for non-interactive environments):

```
export CLOUDFLARE_API_TOKEN=...
export CLOUDFLARE_ACCOUNT_ID=...   # only needed with multiple accounts
```

Then deploy:

```
bin/deploy
```

which is equivalent to:

```
bundle exec jekyll build
npx wrangler pages deploy --branch=main --commit-dirty=true
```

Preview deployment (does not touch the production domains):

```
CF_PAGES_BRANCH=preview bin/deploy
```

### Configuration notes

- `wrangler.jsonc` sets the Pages project name (`xinminlabs`) and points
  `pages_build_output_dir` at `build/`.
- The project already exists and its production branch is `main`, while this
  repo's default branch is `master`. `bin/deploy` therefore hardcodes
  `--branch=main`; letting wrangler infer the branch would silently deploy a
  preview instead of production.
- The custom domains `xinminlabs.com` and `www.xinminlabs.com` are already
  attached to that Pages project.
