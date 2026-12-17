# Namespace Oddity

A small Hugo site for notes and articles about software, cloud and self-hosted infrastructure.

The site uses the [PaperMod](https://github.com/adityatelange/hugo-PaperMod) Hugo theme, loaded as a Hugo module. Theme settings are under `[params]` in `hugo.toml`; see the [PaperMod wiki](https://github.com/adityatelange/hugo-PaperMod/wiki) for the options.

## Edit the pages

- `content/_index.md` is the home page.
- `content/about.md` is the top-level About page at `/about/`.
- `content/posts/` is where blog articles go.

To preview locally, install Hugo, Git and Go, then run `hugo server` from this directory. Hugo downloads the theme module on the first build. Open the address Hugo prints, usually `http://localhost:1313/`.

To write a post locally, run:

```sh
hugo new content content/posts/my-first-post.md
```

Replace the sample text and change `draft: true` to `draft: false` when the post is ready. Commit and push to `main`; the GitHub Actions workflow builds and publishes the site.

The deployment workflow is in `.github/workflows/hugo.yaml`. In the GitHub repository, set **Settings → Pages → Build and deployment → Source** to **GitHub Actions**.
