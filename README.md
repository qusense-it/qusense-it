# QuSense-IT website (ISIT 2027 workshop)

Plain static site: no build step, no frameworks, no external requests (no Google Fonts, no trackers), so no cookie banner is needed.

```
index.html          all the content
assets/style.css    layout and colours
assets/favicon.svg  tab icon
```

Preview locally by double-clicking `index.html`.

## Publish on GitHub Pages

1. **Create the repository.** On github.com click **+** (top right) → **New repository**. Name it `qusense-it`, set it to **Public**, and do **not** tick "Add a README" (this folder already has one). Click **Create repository**.
2. **Upload the files.** On the empty repository page click **uploading an existing file**. Drag `index.html`, `README.md` and the whole `assets` folder into the browser window: drag the *contents* of this folder, not the folder itself, so that `index.html` sits at the top level of the repository. Click **Commit changes**.
3. **Turn on Pages.** In the repository go to **Settings** → **Pages** (left sidebar). Under **Build and deployment**, set **Source** to **Deploy from a branch**, choose branch **main** and folder **/ (root)**, then **Save**.
4. **Wait about a minute** and reload the Pages settings page. It shows the address, `https://YOUR-USERNAME.github.io/qusense-it/`. Send this to the ISIT workshop chairs.

If the page shows without colours or layout, `assets/style.css` is not where it should be: check that the repository has an `assets` folder containing `style.css`.

## Edit the site

1. In the repository, click `index.html`, then the **pencil icon** (top right of the file).
2. Make the change and click **Commit changes**. The live site updates in about a minute.

What to look for in `index.html`:

- **Things still to fill in** are tagged `class="todo"` and appear highlighted in yellow on the page. Search the file for `todo`.
- **Sections** are marked with `==== NAME ====` comments (HERO, NEWS, ABOUT, THEMES, PROGRAMME, CALL FOR CONTRIBUTIONS, VENUE & REGISTRATION, ORGANIZERS, CONTACT).
- **News:** copy the `<li>` line in the NEWS section and put the newest on top.
- **Speakers in the programme:** add `<span class="who">Name (Affiliation)</span>` after the session title in its row.
- **Morning tutorial:** its rows are already in the PROGRAMME table, hidden inside a comment. To show them, delete the two lines marked `MORNING TUTORIAL` and `END-HIDDEN`.
- **Organizer homepages:** `<h3><a href="https://...">Name</a></h3>`.

## Let co-organizers edit

**Settings** → **Collaborators** → **Add people**, and enter their GitHub usernames. They can then edit from the browser as above. Every change is recorded under the **Commits** link, and any version can be restored.

## Optional

- **Neutral address.** Create a free GitHub organization named e.g. `qusense-it` and make the repository there with the name `qusense-it.github.io`: the site is then at `https://qusense-it.github.io/`.
- **Custom domain.** Buy a domain (about €10 a year) and enter it under **Settings** → **Pages** → **Custom domain**.
