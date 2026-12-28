# ruby-node-playwright

CI base image bundling Ruby, Node, and Playwright (chromium) for the org's Ruby/Rails projects. Lets CI jobs skip the per-run `apt` install, Node setup, and Playwright browser download.

Published to `ghcr.io/lineofflight/ruby-node-playwright` with Ruby-versioned tags (`:4.1`, `:4.1.0` and `:4.0`, `:4.0.10`) alongside `:latest`.

## What's baked

- Ruby 4.1.0 (`:4.1`, `:4.1.0`) or 4.0.10 (`:4.0`, `:4.0.10`), on `rubylang/ruby:<version>-dev-noble` bases
- System packages: `libpq-dev`, `libyaml-dev`, `pkg-config`
- Node.js 24 (current Active LTS)
- Playwright 1.64.1 chromium + OS dependencies

Gems and npm packages are intentionally not baked: they change too often and stay on CI caches in the consuming repo.

## Usage

```yaml
jobs:
  checks:
    runs-on: self-hosted
    container:
      image: ghcr.io/lineofflight/ruby-node-playwright:4.0
    steps:
      # ... gems from cache + bundle, npm ci, then run checks/tests
```

Pin to a Ruby minor tag (such as `:4.0`) so repos can upgrade Ruby independently. Keep the consumer's `playwright` npm version in sync with the baked version (`1.64.1`) so the browser isn't re-downloaded at job time.

## Rebuilds

`.github/workflows/build.yml` rebuilds and pushes on every push to `main`, weekly (base-image security patches), and on manual dispatch. Add or bump Ruby versions in the workflow matrix (and default `ARG RUBY_VERSION` in `Dockerfile`), and bump Node or Playwright in `Dockerfile`.
