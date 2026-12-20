# Tangent

Simple mind maps with markdown notes on every idea.

Start with one idea in the middle and branch out. Every node can carry markdown notes in the side panel, so the map holds the outline and the notes hold the detail. The map lays itself out as you go, or turn that off and put things where you want them.

**Good for:** Scoping an incident before you dive in, planning a talk or a post, and getting a messy problem out of your head and onto one screen.

- `Tab` adds a child, `Enter` adds a sibling, `Space` or double-click renames, `Delete` removes, arrows move around
- Drag a node onto another to move it (and everything under it) there; drag up or down to reorder
- Markdown notes: headings, **bold**, *italic*, `code`, lists, `- [ ]` tasks, links, quotes, code blocks and tables. Images are never loaded, and raw HTML is shown as text
- Auto layout (Map → Auto layout) keeps it tidy; switch it off for free placement, then **Tidy up now** whenever you want
- Undo and redo (`⌘Z` / `⌘⇧Z`) for everything, notes included
- Save as a `.tangent.json` map file, export a markdown outline or a PNG image
- Open a map file or any markdown file: headings become the branches and the text under each heading becomes its notes, so a markdown export opens straight back up
- Drag the divider beside the notes to make the column wider or narrower (double-click resets it)
- Light and dark themes
- **Download** (top right) saves Tangent as one HTML file to run locally, offline

**Live:** https://jon.glass/tangent/

Links: `?sample=1` opens the sample map.

A single self-contained page with no build step. Open `index.html` or serve the folder over HTTPS. Nothing leaves your browser: the current map is saved in this browser's local storage, so export a map file for anything you want to keep or share.

## License

MIT © 2026 [Jon Glass](https://jon.glass/). Use it however you like; just keep the copyright notice. See [LICENSE](LICENSE).
