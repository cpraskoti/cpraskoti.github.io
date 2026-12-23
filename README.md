# cpraskoti.github.io

Source for my personal website, [cpraskoti.github.io](https://cpraskoti.github.io), built with
[Jekyll](https://jekyllrb.com) and the [Academic Pages](https://github.com/academicpages/academicpages.github.io) theme.
GitHub Pages rebuilds the site on every push to `main`.

| To change | Edit |
| --- | --- |
| Home page, skills, news | `_pages/about.md` |
| Experience and education | `_pages/work-experience.md` |
| Projects | `_pages/projects.md` |
| Publications | `_pages/publications.md` |
| Talks | one file per talk in `_talks/` |
| Resume | replace `assets/pdf/CV.pdf` (keep the name so existing links work) |
| Header links | `_data/navigation.yml` |
| Name, bio, contact links | `_config.yml` |

## Preview locally

```sh
docker compose up    # then open http://localhost:4000
```
