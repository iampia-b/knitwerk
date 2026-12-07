# Knitwerk site (GitHub Pages)

The two public pages App Store Connect needs for the store app **Knitwerk** (see `..\Knitting\docs\app-store-plan.md`, D6):

- `index.html`: Support URL → `https://iampia-b.github.io/knitwerk/`
- `privacy.html`: Privacy Policy URL → `https://iampia-b.github.io/knitwerk/privacy.html`

English + German on each page. Plain HTML, no scripts, fonts, images or trackers (a CSP blocks anything external). `.nojekyll` makes Pages serve the files as they are.

**This repo is public.** Only these pages go here: never app code, notes or anything private.

## Keep in step with the app
- The German page names app labels ("Anleitungen", "Mit einem Beispiel ausprobieren", "Mehr", "Alle Daten exportieren", "Aus einem Export importieren"): match them to the German translation when it exists.
- If the app becomes paid: add the "Purchases / Käufe" section to `privacy.html` (see the comment at its top).
- Any change to what the app stores or which permissions it uses: update `privacy.html` and its date.

## Publish (first time)
```
gh repo create knitwerk --public --source . --push
gh api -X POST repos/iampia-b/knitwerk/pages -f "source[branch]=main" -f "source[path]=/"
```
Afterwards a `git push` updates the pages within a minute or two.
