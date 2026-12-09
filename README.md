# website - personal academic site

Personal academic website of **Vu Hoang Minh Doan** — Research Professor at Pukyong
National University, Busan, South Korea. Built with
[Jekyll](https://jekyllrb.com) on the [AcademicPages](https://github.com/academicpages/academicpages.github.io)
template and served by GitHub Pages.

## Published at

<https://tatanolextra.github.io/website/> - GitHub Pages, built from the `main`
branch of `tatanolextra/website`. Push to `main` and the site rebuilds within a
minute or two.

Because this is a *project* site rather than a `<username>.github.io` user site,
`_config.yml` carries `baseurl: "/website"`. If the site ever moves to a user
site (an account named after the owner, repository `<username>.github.io`), set
`baseurl` back to `""` and update `url`.

## Where the content lives

| What | Where |
| --- | --- |
| Name, bio, sidebar links, site URL | `_config.yml` (the `author:` block) |
| Header menu | `_data/navigation.yml` |
| Home page text, research interests, education, contact | `_pages/about.md` |
| First / co-first / corresponding-author papers, one file each | `_publications/` |
| Co-authored papers, one list | `_data/coauthored.yml` |
| Industrial projects, one file each | `_portfolio/` |
| Profile photo | `images/profile.png` |
| Listing styles | `assets/css/custom.css` |

### Adding a publication

Copy any file in `_publications/`, change the front matter and the body. The
fields that matter:

- `category:` — `lead` (first / co-first / corresponding author), `chapters`
  (book chapters) or `under_review`. Section titles come from
  `publication_category` in `_config.yml`.
- `selected: true` — also show it in the *Selected Work* block on the home page.
- `role:` — the badge shown next to the entry, e.g. `"First Author"`. Files
  where the exact role still needs confirming carry a commented-out `role:` line.
- `paperurl:` — the DOI link shown as the **DOI** button.

### Running it locally (optional)

Needs Ruby. From this folder:

```sh
bundle install
bundle exec jekyll serve --livereload
```

Then open <http://localhost:4000>.
