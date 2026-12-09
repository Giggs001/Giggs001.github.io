# AGENTS.md

A one-page personal site for Gideon Ebuka Okolie, served by GitHub Pages at https://giggs001.github.io.

## Where things live

- `index.html`: the whole site. One page, no other routes.
- `styles.css`: all styling. No inline styles.
- `docs/FACTS.md`: the only source of facts about Gideon. Every name, date, number and link on the page must come from it.
- `.github/workflows/`: checks and the Pages deploy.

## Conventions

- Plain HTML and CSS. No framework, no build step, no JavaScript, no external fonts, scripts or trackers.
- The page should read like a typed document: a heading, short paragraphs, simple lists and plain links. No cards, boxes, badges, icons, emoji, gradients, hero banners or animations.
- Use the system font stack and black or near-black text on white. One link colour.
- Write in plain first person. No marketing words ("passionate", "cutting-edge", "leveraging", "results-driven" and so on).
- Copy numbers exactly as they appear in `docs/FACTS.md`. Do not round, combine or add metrics. If a fact you need is missing, stop and ask in the ticket instead of inventing it.
- Facts must match `docs/FACTS.md` exactly (names, dates, numbers, titles, links), but the sentences around them should read naturally. Do not paste a FACTS.md line into the page as a whole sentence ("My education is a B.Sc. ...", "Current role: ..."). Write ordinary first-person sentences and put the exact facts inside them. Short labelled lists, such as the Contact links, are fine as lists.
- External links get `rel="noopener"`. The email address is a `mailto:` link.
- Semantic HTML: one `h1`, sections with `h2`, real lists. Every image (if any) has alt text.

## Checks to run before opening a PR

```bash
npx --yes html-validate index.html
```

Then open `index.html` in a browser at 360px and 1280px wide. Nothing may scroll sideways, and the page must be fully readable with CSS disabled.

## Traps

- The repo is edited on Windows and served from Linux. GitHub Pages paths are case-sensitive, so `Styles.css` and `styles.css` are different files there. Keep all filenames lowercase.
- `.gitattributes` forces LF line endings. Do not commit CRLF.
- Do not publish the phone number, even though it is on the CV.
- The deploy publishes only the files copied into `_site` (see the copy step in `.github/workflows/deploy.yml`). Any new file the page needs, such as an image or a second stylesheet, must also be added to that copy step, or it will be missing from the live site.
- Pushing changes under `.github/workflows/` needs a credential with the `workflow` scope. If a push is rejected for that reason, report it in the ticket rather than working around it.
