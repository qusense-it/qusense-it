# QuSense-IT website (ISIT 2027 satellite workshop)

Live at https://qusense-it.github.io/qusense-it/

Plain static site: no build step, no frameworks, no external requests (no Google Fonts, no trackers), so no cookie banner is needed.

```
index.html          all the content
assets/style.css    layout and colours
assets/favicon.svg  tab icon
```

## Replace files with a new version

1. On the repository page click **Add file** → **Upload files**.
2. Drag in `index.html`, `README.md` and the `assets` folder (the contents of the unzipped folder, not the folder itself).
3. Click **Commit changes**. Files with the same name are overwritten; the live site updates in about a minute.

This replaces the whole file, so any edit made directly on GitHub in the meantime is lost unless it is also in the new file.

## Make a small edit on GitHub

1. Click `index.html` in the repository, then the **pencil icon** (top right of the file).
2. Find the text with Ctrl+F (Cmd+F on Mac), change it, and click **Commit changes** (twice: the second one confirms).
3. Wait about a minute and reload the site. If nothing changed, force a reload with Ctrl+F5 (Cmd+Shift+R on Mac).

To undo: **Commits** (clock icon above the file list) shows every change; open `index.html` at an earlier commit, copy its text and paste it back, or ask whoever made the change.

### Three rules that avoid almost every problem

- **Edit only the text between tags.** A tag is anything inside `<` and `>`. In `<li>Covert sensing</li>` you may change `Covert sensing` and nothing else.
- **Every opening tag has a closing one** (`<li>` … `</li>`, `<p>` … `</p>`). To add an item, copy a whole line including both tags; to remove one, delete the whole line.
- **Write `&amp;` for an ampersand** in text (as in `Venue &amp; registration`). Accented letters and dashes can be typed normally.

### Where things are

Sections are marked with comments like `<!-- ==== NEWS ==== -->`. Things still to fill in are marked with comments starting with `TODO`: search for `TODO`.

| To do this | Do this |
|---|---|
| Add a news item | In NEWS, copy the `<li><time …>…</li>` line, paste it above the existing one, change date and text |
| Add or remove a theme keyword | In THEMES, add or delete a `<li>Keyword</li>` line |
| Change a time or session title | In PROGRAMME, edit the text in that `<tr>` line |
| Add a speaker to a session | Add `<span class="who">Name (Affiliation)</span>` after the session title, before `</td>` |
| Show the morning tutorial | In PROGRAMME, delete the two lines marked `MORNING TUTORIAL` and `END-HIDDEN` |
| Set the deadlines | In CALL FOR CONTRIBUTIONS, replace `to be announced` |
| Add the EDAS link | In CALL FOR CONTRIBUTIONS, put the address in place of `https://edas.info/`, delete the two `EDAS-HIDDEN` lines, and delete the "link will be posted here" sentence |
| Add a link anywhere | `<a href="https://address">visible text</a>` |
| Link an organizer's homepage | `<h3><a href="https://address">Name</a></h3>` |
| Make text bold | `<strong>text</strong>` |

Comments (`<!-- like this -->`) are not shown on the page. Never type two hyphens in a row inside one.

## Let co-organizers edit

In the organization: **People** → **Invite member**. Or per repository: **Settings** → **Collaborators and teams** → **Add people**.

## Optional: shorter address

Renaming the repository to `qusense-it.github.io` (**Settings** → **General** → **Repository name**) moves the site to `https://qusense-it.github.io/`. The current address then stops working, so do it before the link is circulated.
