# legal — guide for coding assistants

Public legal documents served as a static site with GitHub Pages: two
hand-written HTML files, no build step, no dependency, no script, no
`README.md`.

## Where things live

| Path | Role |
|---|---|
| `index.html` | list of the published documents, one link per document |
| `jetbrains-plugins-eula.html` | End User License Agreement for the JetBrains plugins, with its own inline `<style>` and a "Last updated" line |

## Checking a change

There are no automated tests, no linter and no CI. Open the edited page in a
browser and read `git diff`. Say so if you could not open the page.

## Project rules

- Everything in this repository is published as is, this file included: no
  secret, no draft text, no private note.
- These are legal texts: do not state a fact about the publisher, the licence
  terms or data handling that the request did not supply.
- A change to the wording of a document moves its "Last updated" date.
- A new document is a new HTML file at the root plus a link in `index.html`.
- The pages are static today: no script, no external stylesheet.
- Documents and commit messages are in English.
