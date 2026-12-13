# Space Station 13

The official website for Space Station 13.

## Build Setup

```bash
# install dependencies
$ bun install

# serve with hot reload at localhost:3000
$ bun dev

# generate the static site in .output/public
$ bun run generate
```

This website is built with NuxtJS. For more information on how that works, check out the [documentation](https://nuxtjs.org).

## Production deployment

On pushes to `master`, GitHub Actions runs CI before generating the site and
uploading `.output/public` to the `spacestation13` Cloudflare Pages project.
Run **Deploy to Cloudflare Pages** from the Actions tab to redeploy `master`
manually with the same CI checks.

Set `CLOUDFLARE_ACCOUNT_ID` and `CLOUDFLARE_PAGES_PROJECT` as GitHub Actions
variables. Set `CLOUDFLARE_API_TOKEN` as a secret in the GitHub `production`
environment. The Cloudflare token needs **Account → Cloudflare Pages → Edit**
for the account that owns the Direct Upload project. The Pages production
branch is `master`.
