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

GitHub Actions generates the site on pushes to `master` and uploads
`.output/public` to the `spacestation13` Cloudflare Pages project. Run
**Deploy to Cloudflare Pages** from the Actions tab to redeploy `master` manually.

Set `CLOUDFLARE_ACCOUNT_ID` and `CLOUDFLARE_PAGES_PROJECT` as GitHub Actions
variables. Set `CLOUDFLARE_API_TOKEN` as a secret in the GitHub `production`
environment. The Cloudflare token needs **Account → Cloudflare Pages → Edit**
for the account that owns the Direct Upload project. The Pages production
branch is `master`.

For the initial cutover, verify the first deployment at
[`spacestation13.pages.dev`](https://spacestation13.pages.dev) before adding
`spacestation13.com` as the project's custom domain. The live server browser
and player counts use `https://node.goonhub.com`, which allows browser requests
from `https://spacestation13.com`. Verify those features on the custom domain
after cutover.
