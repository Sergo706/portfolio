# Personal Portfolio

This repository contains the source code for my personal portfolio website.

The application uses [Nuxt](https://nuxt.com), [Nuxt UI](https://ui.nuxt.com), [Tailwind CSS](https://tailwindcss.com), [Nuxt Content](https://content.nuxt.com) to manage content, and a custom read-only Git repository viewer.

You can check it out [here](https://riavzon.com).

The site is statically generated; however, the Git viewer is purely client-side.

Beyond standard portfolio features, this repository serves as a serverless, read-only Git infrastructure. It includes a custom-built Git repository viewer that parses bare repositories natively in the browser. Instead of exposing repository contents through an API, the application downloads Git packfiles via the Git Dumb HTTP protocol and reconstructs the repository client-side using [isomorphic-git](https://isomorphic-git.org/). Trees, blobs, commits, history, and diffs are derived directly from Git objects in the browser.

> The Git features will not work properly on massive repositories (QEMU, the Linux kernel, etc.). For this scale, consider looking into [cgit](https://git.zx2c4.com/cgit/about/) or similar.

> **Note:** [Cloudflare](https://www.cloudflare.com/) (serving bare repos directly from a public [R2](https://developers.cloudflare.com/r2/) custom domain) is no longer optional. Proxying Git objects through the `/api/git-proxy` Nitro endpoint became expensive and unsustainable under heavy traffic spikes, so the proxy was removed. To view the diff or grab the original proxy/self-hosted implementation, see commit [`7773f16`](https://riavzon.com/repo/portfolio/commit/7773f16bc46752e863a93605538e476a9dbed9b7). The old URL (`https://riavzon.com/api/git-proxy/portfolio.git`) no longer works—use [`https://git.riavzon.com/repos/portfolio.git`](https://git.riavzon.com/repos/portfolio.git) instead.

## Features

### Git

* Clones and reads bare repositories directly in the browser using [isomorphic-git](https://isomorphic-git.org/).

* Calculates character-level diffs on the client using the [`diff`](https://github.com/kpdecker/jsdiff) library, supports both split and unified views, and weaves them into server-rendered [Shiki](https://shiki.style/) HTML tokens.

* Virtual File System: Uses [lightning-fs](https://github.com/isomorphic-git/lightning-fs) backed by [IndexedDB](https://developer.mozilla.org/en-US/docs/Web/API/IndexedDB_API) to cache repository objects, reducing bandwidth usage and load times for repeat visits.

* Has file views with code highlighting, tree views, commit trees, and filtering functionality.

* Uses aggressive caching with a global memory cache and IndexedDB fallbacks.

#### Performance & Limitations

You may notice that some files in a folder tree display a **"View History"** label instead of their latest commit message. This occurs because the browser limits its search to a maximum of 1000 commits per folder to conserve CPU and ensure fast load times. If a file hasn't been modified within the last 1000 commits, the initial scan skips it. Clicking "View History" routes you directly to the file or folder's individual view, where its older commit history will be dynamically fetched and displayed.

You can modify this behavior and the limit at `app/workers/git.worker.ts`.

There are forks of the [Nuxt framework](https://github.com/nuxt/nuxt) hosted at [riavzon.com/repo/nuxt](https://riavzon.com/repo/nuxt) and [cURL](https://github.com/curl/curl) hosted at [riavzon.com/repo/curl](https://riavzon.com/repo/curl) to let you see the speed and limitations in action, and to help you decide if this client-side architecture is the right fit for your projects.

### Portfolio

* Write and manage blog posts and content with [Nuxt Content](https://content.nuxt.com).
* Integrates with [Resend](https://resend.com) for contact forms.
* Integrates with [Cal.com](https://cal.com) to schedule meetings.
* Integrates with [Cloudflare Turnstile](https://www.cloudflare.com/products/turnstile/) for the contact form.

## Usage

### Using Cloudflare

If you decide to use this repository for your own portfolio, you will need to modify `scripts/getPublicRepos.mjs` to point to your account, create a [GitHub App](https://docs.github.com/en/apps/creating-github-apps) with configured webhooks pointing to `https://your-domain.com/webhooks/repos-sync`, configure an appropriate secret, and provide it as the `NUXT_WEBHOOK_SECRET` environment variable. Then simply install the GitHub App on all your repositories.

Your webhook needs to fire on **Create**, **Push**, **Repository**, **Delete**, and **Release** events.

Once you have a GitHub App, create a [GitHub Personal Access Token](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens) with **Read** access to code and metadata, and **Read & Write** access to Actions, allowing the application to trigger the `sync-repos.yml` workflow.

At this point, every time you make a change to one of your repositories, [GitHub](https://github.com/) will fire a webhook to `/webhooks/repos-sync`. This handler validates that the request is coming from GitHub and triggers the workflow at:

`https://api.github.com/repos/${owner}/${portfolioRepo}/actions/workflows/sync-repos.yml/dispatches`

where `${portfolioRepo}` is `portfolio` and `${owner}` is `pushPayload.repository.owner.login`, for public repositories.

The workflow uploads the bare repositories generated by `scripts/getPublicRepos.mjs` to the configured [Cloudflare R2](https://developers.cloudflare.com/r2/) bucket using the credentials configured in your repository secrets:

```bash
CLOUDFLARE_R2_ACCOUNT_ID: secrets.CLOUDFLARE_R2_ACCOUNT_ID
CLOUDFLARE_R2_ACCESS_KEY_ID: secrets.CLOUDFLARE_R2_ACCESS_KEY_ID
CLOUDFLARE_R2_SECRET_ACCESS_KEY: secrets.CLOUDFLARE_R2_SECRET_ACCESS_KEY
CLOUDFLARE_R2_BUCKET: secrets.CLOUDFLARE_R2_BUCKET
```

Then go to your Cloudflare account and supply the following environment variables:

```bash
NUXT_RESEND_API_KEY=your_resend_api_key
NUXT_TURNSTILE_SECRET_KEY=your_turnstile_secret_key
NUXT_PUBLIC_TURNSTILE_SITE_KEY=your_turnstile_site_key
NUXT_WEBHOOK_SECRET=the_webhook_secret
NUXT_GITHUB_TOKEN=the_pat_you_generated
```

Finally, bind the R2 bucket you want to use to the `R2_BUCKET` environment variable.

### Self-hosting

If you do not want this behavior, supply the `NUXT_REPOS_DIR` environment variable, or simply make sure all repositories you want to expose are located in `cwd/repos`.

This option does not require GitHub webhooks, buckets, or any additional infrastructure. It also does not include any automation except the `scripts/getPublicRepos.mjs` script.

### Site Configuration

To modify the site name, URL, and related settings, edit `nuxt.config.ts` and `app/app.config.ts` with your data.

To modify the site's content, edit the files in the `content/` directory before building or deploying the site.

### Environment Variables

* `NUXT_RESEND_API_KEY` - Used for receiving emails from leads. Emails will be sent using this key to your configured email address (Required). Change the receiving email in `server/api/contact.post.ts`.
* `NUXT_TURNSTILE_SECRET_KEY` - Secret key for the [Cloudflare Turnstile](https://www.cloudflare.com/products/turnstile/) CAPTCHA used by the contact form (Required).
* `NUXT_PUBLIC_TURNSTILE_SITE_KEY` - Public site key for the Cloudflare Turnstile CAPTCHA (Required).
* `NUXT_WEBHOOK_SECRET` - Secret used to verify that webhook requests originate from your GitHub App (Required when using Cloudflare).
* `NUXT_GITHUB_TOKEN` - GitHub Personal Access Token used to trigger the synchronization workflow (Required when using Cloudflare).
* `NUXT_REPOS_DIR` - Directory containing your repositories. Defaults to `cwd/repos` when omitted and when an R2 bucket binding is not configured.

## Local Development

You will need [Node.js](https://nodejs.org/) and [npm](https://www.npmjs.com/) installed to run the project locally.

Clone the repository:

```bash
git clone https://github.com/Sergo706/portfolio.git
cd portfolio
```

Or:

```bash
git clone https://git.riavzon.com/repos/portfolio.git
```

Install dependencies:

```bash
npm install
```

### Configure environment variables.

Create a `.env` file in the root directory. You will need to provide the required keys for the contact form and Git proxy to function fully during local development.

```bash
NUXT_RESEND_API_KEY=your_resend_api_key
NUXT_TURNSTILE_SECRET_KEY=your_turnstile_secret_key
NUXT_PUBLIC_TURNSTILE_SITE_KEY=your_turnstile_site_key
NUXT_WEBHOOK_SECRET=the_webhook_secret
NUXT_GITHUB_TOKEN=the_pat_you_generated
NUXT_REPOS_DIR=local_development_dir
```

Start the Nuxt development server:

```bash
npm run dev
```

The application will be available at `http://localhost:3000`.

## Deployment

This application is built for the [Cloudflare Pages](https://pages.cloudflare.com/) environment. Deployment is fully automated via [GitHub Actions](https://github.com/features/actions) (`.github/workflows/deploy.yml`).

To build the application manually for production:

```bash
npm run build
```

This generates the `.output` directory containing the Nitro server and static public assets, ready to be deployed.
