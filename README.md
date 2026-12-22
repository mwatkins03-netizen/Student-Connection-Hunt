# Student Connection Hunt (prototype)

A face-to-face icebreaker for a residence hall. Each resident answers 25 quick questions, the app shows three or four people to find, and the group talks until it works out what they have in common. Six rounds, then cookies.

This is a prototype made so the idea can be tried and revised. It is not ready for use with real residents.

## What it does and does not do

- Everything runs in the browser. There is no server, no account and no AI while you play.
- The other 119 residents are invented on your device each time. No real student names or answers are included.
- Your name and answers are saved only in your own browser. The Organizer tab has a button that deletes them.
- Rounds cannot start on every phone at once. That needs a shared database, which a real version would add.

## Put it on GitHub Pages

1. Create a new repository on GitHub.
2. Upload every file in this folder, including `.nojekyll`.
3. In the repository, open Settings, then Pages. Under Branch choose `main` and `/ (root)`, then Save.
4. After a minute the site is live at `https://YOUR-USERNAME.github.io/REPOSITORY-NAME/`.

## Edit it

Everything is in `index.html`.

- Questions, answer choices, hints and discussion topics: the `QUESTIONS` list.
- Hidden connections such as "brass instruments": the `LINKS` list.
- Colors and fonts: the `:root` block near the top.

## Credits

Idea by Rory Ledbetter, Senior Faculty Fellow and Associate Professor, Residential College South and Department of Theatre & Film, University of Mississippi. Prototype built for the Grove Lab by Marc Watkins.

Colors and typefaces follow the University of Mississippi website. Headings use Archivo Expanded as a stand-in for the university's licensed face, Termina. No university logos or marks are used. This is not an official University of Mississippi service.

## AI disclosure

The code, the answer choices, the hints and the discussion topics were drafted with Anthropic's Claude and are waiting for Rory's revisions. The 25 questions are Rory's.
