# Madhu Mausam Thapa — Portfolio Website

Built with [Quarto](https://quarto.org/) and deployed via GitHub Pages from the `docs/` folder.

## What to edit (everything is modular)

| To change…                    | Edit this file                         |
|-------------------------------|----------------------------------------|
| Add / edit a **project**      | `projects/<name>.qmd` (copy `projects/_template.qmd`) |
| Add a **publication / talk**  | `data/publications.yml` (copy a block) |
| Add a **news item** (homepage)| `data/news.yml` (copy a block)         |
| Resume page text              | `about.qmd`                            |
| Resume PDF                    | replace `assets/Madhu-Resume.pdf`      |
| Navbar / site settings        | `_quarto.yml`                          |
| Colours / card styles         | `styles.css`                           |

Project cards on the homepage and `projects.qmd` are generated automatically from every `.qmd`
in `projects/` (files starting with `_` are ignored). Set `order:` in a project's front matter
to control its position. Publications appear on both `publications.qmd` and the Resume page,
from the same YAML file, so you only edit one place.

## Publish

```bash
quarto render          # rebuilds docs/
git add .
git commit -m "Update site"
git push
```
