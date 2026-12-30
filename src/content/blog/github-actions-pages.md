---
title: "How GitHub Actions builds and deploys this blog"
category: DevOps
description: "Follow a Markdown post from a push to main through Astro’s build job and on to GitHub Pages."
pubDate: 2026-12-30
---

I can fix a typo in a Markdown file, push one commit, and leave the rest to GitHub Actions. So why does the workflow need two jobs?

The **build** job turns the repository into a set of files a browser can read. The **deploy** job publishes those files to GitHub Pages. The link between them is an **artifact**, a package of files saved by one job for another to use.

![A push to main triggers a build that packages the site as a Pages artifact. Deployment publishes that package to the web.](../../assets/pages-pipeline.svg)

## What starts a run?

The rules live in [astro-gh-pages.yml](https://github.com/Behton/behton.github.io/blob/main/.github/workflows/astro-gh-pages.yml). Here’s the part that decides when to run.

```yaml
on:
  push:
    branches: [main]
  workflow_dispatch:
```

A push to `main` starts a run, including a push that merges a pull request. Pushing only to a feature branch won’t publish a draft. Saving a file locally changes the preview on my machine, but GitHub hasn’t seen that edit yet.

The second trigger lets me [start a run manually](https://docs.github.com/en/actions/how-tos/manage-workflow-runs/manually-run-a-workflow). With the workflow on the default branch and write access to the repository, I can open **Actions → Deploy to GitHub Pages → Run workflow**, select `main`, and run it without making another commit.

## What happens to a Markdown file?

Take the post about asking AI better coding questions. The filename gives Astro the slug `asking-ai`. The blog route uses that slug to decide where the finished HTML belongs.

![The source file src/content/blog/asking-ai.md becomes dist/blog/asking-ai/index.html and is served at behton.github.io/blog/asking-ai/.](../../assets/pages-article.svg)

The build job runs on a fresh Ubuntu machine. These are the active steps in this repository, with the display names omitted.

```yaml
build:
  runs-on: ubuntu-latest
  steps:
    - uses: actions/checkout@v7
    - uses: withastro/action@v6
```

1. **Check out the commit.** The runner gets the source files for this run, including the Markdown, Astro layouts, and package lockfile.
2. **Install dependencies.** The [Astro action](https://github.com/withastro/action) detects npm from `package-lock.json` and installs the project’s dependencies.
3. **Build the site.** The build script in `package.json` runs `astro build`. Astro reads the articles, applies the layouts, and writes the static site to `dist/`.
4. **Upload the artifact.** The same Astro action packages the output for GitHub Pages.

That one Markdown file contributes to several outputs. Change its title and the next build updates the article, the blog archive, the RSS feed, and the homepage if it’s among the three newest posts.

## How does the site go live?

The deploy job runs on a separate Ubuntu machine. The line I look for first is `needs: build`.

```yaml
deploy:
  needs: build
  runs-on: ubuntu-latest
  environment:
    name: github-pages
    url: ${{ steps.deployment.outputs.page_url }}
  steps:
    - id: deployment
      uses: actions/deploy-pages@v5
```

If the build fails, GitHub skips deployment and the previous site stays online. If it succeeds, the deployment action publishes the artifact from that run. It doesn’t rebuild the project. The action returns the published URL, which GitHub displays alongside the deployment.

The workflow grants three permissions. `contents: read` lets checkout read the repository. `pages: write` allows a Pages deployment. `id-token: write` lets the job request an identity token so GitHub can verify the deployment’s origin. GitHub explains these requirements in its [guide to custom Pages workflows](https://docs.github.com/en/pages/getting-started-with-github-pages/using-custom-workflows-with-github-pages).

## How I check a release

For the initial setup, I select **GitHub Actions** as the source under **Settings → Pages → Build and deployment**, following the [Astro deployment guide](https://docs.astro.build/en/guides/deploy/github/).

Before pushing, I run the build locally from the repository root.

```sh
npm ci
npm run build
```

Then I check `dist/blog/asking-ai/index.html` for the edit. After pushing to `main`, I open the [workflow runs](https://github.com/Behton/behton.github.io/actions/workflows/astro-gh-pages.yml), match the run to my commit, and follow the deployment link to check the published article.

## Where to look when a post is missing

- **No run appeared.** Check which branch received the commit. This workflow only starts automatically on pushes to `main`.
- **Build failed.** Open the first failing step. If Astro reports a content error, check the Markdown header for a missing title, description, or publication date.
- **Build passed but deployment failed.** Check the Pages source, workflow permissions, and any protection rules on the `github-pages` environment.
- **Both jobs passed.** Compare the deployed commit with the one containing the edit. Check the [full blog archive](/blog/) before assuming a post is missing. The homepage only lists three.

For a typo fix, my last check is simple. I open the published article and look for the corrected sentence.