# Tangent

Simple mind maps with markdown notes on every idea.

Start with one idea in the middle and branch out. Every node can carry markdown notes in the side panel, so the map holds the outline and the notes hold the detail. The map lays itself out as you go, or turn that off and put things where you want them.

**Good for:** Scoping an incident before you dive in, planning a talk or a post, and getting a messy problem out of your head and onto one screen.

- `Tab` adds a child, `Enter` adds a sibling, `Space` or double-click renames, `Delete` removes, arrows move around
- Drag a node onto another to move it (and everything under it) there; drag up or down to reorder
- Collapse a branch with the badge on its outer edge or `/`; a collapsed branch shows how many ideas it holds. **Map → Collapse to main branches** and **Expand everything** do the whole map at once
- Link any two ideas, even on different branches: press `L` (or **Link to…**), then pick the other one. Links are dotted lines with an optional label; click one to jump to its far end
- Focus on one branch (`B`) to see only that part of the map. `Esc` or **Show whole map** goes back
- Mark an idea confirmed, suspected, ruled out or to do (`1` to `4`, `0` clears it), and filter by status in Find
- Find (`⌘F`) searches names and notes, opening any collapsed branch that hides a match
- The **Tasks** tab (`T`) lists every `- [ ]` task on the map. Tick them there, or click an idea's name to go to it
- Markdown notes: headings, **bold**, *italic*, `code`, lists, `- [ ]` tasks (tick them right in Preview), links, quotes, code blocks and tables. Images are never loaded, and raw HTML is shown as text
- Auto layout (Map → Auto layout) keeps it tidy; switch it off for free placement, then **Tidy up now** whenever you want
- Undo and redo (`⌘Z` / `⌘⇧Z`) for everything, notes included
- Keep as many maps as you like: **Map → Your maps** lists them. New map and opening a file add a map instead of replacing one
- Two tabs on the same map stay in step: a change in one shows up in the other (Undo gets your version back)
- **Export → Back up all maps** saves every map in one file, and **Map → Open file…** restores it. Restoring never overwrites: a map that has changed since comes back as a copy
- Save as a `.tangent.json` map file, export a markdown outline or a PNG image
- Open a map file or any markdown file: headings become the branches and the text under each heading becomes its notes, so a markdown export opens straight back up
- Paste (`⌘V`) a bulleted list, a markdown table or cells from a spreadsheet to add them under the selected idea, or use **Map → Add a file under this idea** for `.csv`, `.tsv`, `.md` and `.txt`. In a table, the first row is the header, the first column names each idea and the other columns become its notes. Up to 1,000 ideas at a time
- Open a `.csv`, `.tsv` or bulleted-list file as a map of its own
- **Export → Copy link to this map** puts the whole map, notes included, inside a link. Anyone with the link can read it, so treat it like the file
- Drag the divider beside the notes to make the column wider or narrower (double-click resets it)
- Light and dark themes
- **Download** (top right) saves Tangent as one HTML file to run locally, offline

**Live:** https://jon.glass/tangent/

Links: `?sample=1` opens the sample map.

### Send data to Tangent in a link

`https://jon.glass/tangent/#data=<URL-encoded text>` opens the text as a new map. It takes a bulleted list, a CSV or markdown table, a markdown outline or a Tangent map file. Add `&name=` to name the map when the text is a list or table.

```python
from urllib.parse import quote
table = "Host,OS\nDC-01,Server 2022\nFILE-01,Server 2019"
print("https://jon.glass/tangent/#data=" + quote(table, safe="") + "&name=Hosts")
```

Everything after the `#` stays in the browser and is not sent to the server. It can still end up in browser history and in any app you paste the link into. Some apps cut long links, so use a file for big maps.

A single self-contained page with no build step. Open `index.html` or serve the folder over HTTPS. Nothing leaves your browser. Your maps are saved in this browser's local storage, so export a map file or back up all maps for anything you want to keep.

## License

MIT © 2026 [Jon Glass](https://jon.glass/). Use it however you like; just keep the copyright notice. See [LICENSE](LICENSE).
