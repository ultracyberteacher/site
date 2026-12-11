# UltraCyberTeacher course site

Everything on the site comes from one file: **content.json**. You never need to touch `index.html` or `style.css`.

## Add a link, video or note to a course

1. On GitHub, open **content.json** and click the pencil icon (Edit).
2. Find the course (search for its name, e.g. `"AP Networking"`).
3. Inside its `"materials": [ ... ]` list, paste a new block. Blocks are separated by commas.

```json
{
  "unit": "Unit 2: Networking basics",
  "type": "link",
  "title": "Lab 3: Packet capture with Wireshark",
  "url": "https://docs.google.com/your-link-here",
  "note": "Due Friday. Work with your lab partner."
}
```

- `type` can be `link`, `video`, `file` or `note`.
- Items with the same `unit` are grouped together, in the order you list them.
- `note` is optional.

4. Click **Commit changes**. The live site updates in about a minute.

### Comma rules (the #1 cause of problems)

- Put a comma **between** blocks: `{ ... },` then the next `{ ... }`.
- **No** comma after the last block in a list.
- An empty list looks like `"materials": []`. To add the first item, put your block between the brackets: `"materials": [ { ... } ]`.

If you make a typo, the site shows a message telling you which line to check.

## Upload a file (PDF, slides, image)

1. On the main repository page click **Add file → Upload files**.
2. Drag your file in. Before committing, add `files/` to the start of the file name so it goes in the files folder (e.g. `files/lab3.pdf`). The easiest way: open the `files` folder first, then use **Add file → Upload files** from inside it.
3. In content.json add a material with `"type": "file"` and `"url": "files/lab3.pdf"`.

Use simple file names: letters, numbers and dashes, no spaces.

## Post an announcement

Add a block to `"announcements"`:

```json
{
  "date": "2026-12-15",
  "title": "CyberPatriot practice round Friday",
  "body": "Meet in room 204 after school.",
  "course": "cyber-2"
}
```

Leave `"course": ""` for an announcement to all courses. Dates are written year-month-day.

## Add a new course

Copy a whole course block in `"courses"`, and give it a new `id` (lowercase, dashes, no spaces). Courses appear on the trail map in the order they're listed.

## Course links to share

Each course has its own address: your site address followed by `#course-` and the course id, e.g.
`https://YOUR-USERNAME.github.io/#course-ap-networking`
