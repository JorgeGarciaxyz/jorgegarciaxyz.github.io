# jorgegarcia.xyz

Personal site and blog built with Jekyll. Setup, build and serve commands are in `README.md`.

## Deployment

The site deploys through classic GitHub Pages. The repo has no GitHub Actions workflow. GitHub builds the site with its own pinned `github-pages` gem, which ships Jekyll 3.x, and ignores `Gemfile`, `Gemfile.lock` and `.tool-versions`. A passing local build does not prove that production builds the same way.

## Testing

Run `bin/verify` after any change to gems, Ruby, Sass, layouts or posts. Start `bundle exec jekyll serve` first. Set `BASE_URL` when the server is not on port 4000.

The script:

- builds the site into a temp folder, so `_site` and `.jekyll-cache` stay untouched, and fails if the build fails;
- prints build warnings without failing on them;
- fails if a compiled stylesheet in `assets/css/` is empty or still contains `@use`, `@import` or a `$variable`;
- fails if a built page, or an internal `href`, `src` or `data` target on one, does not return 200 from the server.

It does not check external links or how the pages look.

After a Ruby upgrade, run `RUBYOPT=-W:deprecated bin/verify` to also list Ruby deprecation warnings from the gems.

For a visual change, open the same page on `http://localhost:4000` and `https://www.jorgegarcia.xyz` in Chrome, take a screenshot of each, and compare them.
