# Project notebook app spec

Dec 19, 2026 · Lauren Escobedo

## Summary

The app is a personal web notebook where each project is its own notebook, and one master page shows every open action item and milestone across all projects by calendar quarter.

Notebooks are organized the way OneNote organizes them, and pages are free canvases. Action items are stored once and shown in both places, so completing one on the master page also completes it on its project page.

## Goals and non-goals

The first version succeeds if you can run every project from it without keeping a second list anywhere else.

**Goals**

- Keep each project’s notes, action items, timelines and images together in one notebook.
- See all pending and upcoming work across projects on one page, by quarter.
- Rearrange anything by dragging it: notebooks, sections, pages and the content on a page.
- Open the same data from any computer with a browser.

**Not in the first version**

- Sharing, assignees, permissions and simultaneous editing. The data is structured so these can be added later.
- A phone layout. Pages will open on a phone, but the canvas is designed for a computer screen.
- Offline editing.

## Organization

Every project is a notebook, and everything inside it belongs to that project automatically.

![Notebook structure: section groups, sections and pages nest inside a notebook, and action items from every page level roll up to the master page](images/notebook-structure.png)

- **Notebook:** has a name, a color and a status of active or archived. The color marks its items on the master page.
- **Section group:** an optional folder for sections. Groups can contain other groups.
- **Section:** a colored tab that holds pages. It can sit directly in a notebook or inside a group.
- **Page:** has a title and a canvas. Pages nest up to three levels: page, subpage and sub-subpage.

### Dragging in the sidebar

| Drag | Drop on | Result |
| --- | --- | --- |
| Notebook | Another position in the list | Reorders notebooks |
| Section or section group | A notebook or section group | Moves it with everything inside |
| Page | Another section | Moves it with its subpages |
| Page | Left or right while dragging | Changes its level, up to three |
| Any item with Ctrl held | Any valid target | Copies it instead of moving it |

Moving a page to another notebook also moves its action items to that project. Copying a page creates new, separate action items.

A drop that would nest pages deeper than three levels is blocked, and the app shows why. Every move can be undone. Deleted notebooks, sections and pages stay in a trash folder for 30 days, and their action items are hidden from the master page until restored.

## Page canvas

A page is a free canvas: click any empty spot and start typing, then drag what you made anywhere.

Everything on a page sits in a container that can be moved, resized, overlapped, copied and deleted. The canvas grows down and to the right as content is added.

| Container | How you add it | What it does |
| --- | --- | --- |
| Note | Click an empty spot and type | Rich text: headings, bold, lists, links, tables |
| Action items | Toolbar button, or type `[]` at the start of a line in a note | A list of one or more items that also appear on the master page |
| Milestone | Toolbar button | Shows its quarter and the progress of its linked items |
| Image | Paste, or drag a file from your computer | Resizes in proportion |
| Timeline | Toolbar button | Draws the page’s action items as cards in quarter columns |

### Dragging on the canvas

- Drag a container by its top edge to move it, or by its side to change its width.
- Drag a line, list entry or action item out of a container to make a new one, or into another container to merge it.
- Drag a container onto a page in the sidebar to move it to that page.
- Select several containers by dragging a box around them, then move them together.

Changes save automatically, and undo covers every move, edit and delete.

### Timeline by quarter

The timeline shows one calendar year as four columns, Q1 to Q4, with each action item as a card in its quarter. Items have no start or due dates to fill in.

![Timeline layout: four quarter columns, with Task 1 spanning Q1 and Q2, Task 2 in Q2, and a strip below for items with no quarter](images/quarter-timeline.png)

- Dragging a card to another column changes its quarter.
- Stretching a card’s edge into the next column makes it span both quarters.
- Items with no quarter wait in a strip below the columns until you drag them up.
- Milestones appear as cards with their own marker.
- Arrows switch to the previous or next year.

Freehand drawing and general flowcharts are not in the first version.

## Action items and milestones

An action item is mainly text, with a checkbox, an optional quarter and an optional milestone. Priority and subtasks are written in the text, not set in separate fields.

**Action items**

- The text can run to several lines.
- You pick a quarter, such as Q1 2027, from a short list. Picking a second one makes the item span both. An exact date, when one matters, goes in the text.
- The project comes from the notebook the item is in, so you never set it.
- Completed items stay on their page, crossed out, and leave the master page’s open list.

**Milestones**

- A milestone has a name and a target quarter, and lives on a page.
- Any action item in the same notebook can be linked to it, including items on other pages.
- It shows progress, such as 3 of 5 done. You mark the milestone itself complete.
- If an item moves to a different notebook than its milestone, the link is removed and the app says so.

## Master page

The master page lists every open action item and milestone from all active notebooks, grouped by calendar quarter and then by project.

- **Quarters:** Q1 is January to March, Q2 April to June, Q3 July to September and Q4 October to December. An item that spans several quarters appears in each of them.
- **Late items:** an unfinished item stays in its original quarters and is marked late once its last quarter ends. A past quarter stays visible until nothing in it is open.
- **No quarter:** these items are in their own group at the bottom, so they aren’t lost.
- **Each row:** shows the checkbox, text, and the project’s name and color. Clicking the project opens the page with that item highlighted.
- **Editing:** you can check off an item, edit its text or drag it to another quarter here. An item listed in two quarters is still one item, so checking it off in one clears it from both, and totals count it once.
- **Filters:** by project, by quarter, milestones only, late only, and show completed.

New items are created on project pages, so every item has a page it belongs to. Archived notebooks are hidden from this page.

## Data model and technical approach

Action items are stored in one table of their own, not inside page content. Project pages, timelines and the master page all read that table, which is what keeps them in step.

| Record | Main fields | Belongs to |
| --- | --- | --- |
| Notebook | Name, color, status, order | User |
| Section group | Name, order | Notebook or another group |
| Section | Name, color, order | Notebook or group |
| Page | Title, level, order | Section, and a parent page if nested |
| Container | Type, position, size, layer, content | Page |
| Action item | Text, first quarter, last quarter, done, completed date, order | Container, and a milestone if linked |
| Milestone | Name, target quarter, done | Container |

An action item’s project is worked out from where it sits, so moving a page can’t leave it under the wrong project. Every record has an owner, which lets sharing be added later without restructuring.

**Proposed stack**

- **App:** React with TypeScript.
- **Note editing:** TipTap, a rich text editor that can hold custom elements such as live action items.
- **Database, sign-in and image storage:** Supabase, which runs on Postgres and can restrict each record to its owner.
- **Canvas and timeline:** custom-built, because the OneNote-style dragging is the core of the app.

If the same page is open in two tabs, the app detects the newer version and never silently overwrites it.

## Build phases

The app is usable for real projects after phase 2, when the master page works.

| Phase | What gets built | Done when |
| --- | --- | --- |
| 1. Notebook | Sign-in, the sidebar structure with dragging, and the canvas with notes | You can build a notebook with nested pages, drag them around, reload and find everything in place |
| 2. Action items | Action items, milestones and the master page | Checking off an item or changing its quarter in either place updates the other |
| 3. Visuals | Images and the quarterly timeline | Dragging a card to another quarter updates the item on its page and on the master page |
| 4. Everyday use | Search across notebooks, trash and restore, and export | A deleted page can be restored with its action items, and all data can be downloaded |

## Open questions

Each question has a default that stands unless changed.

| Question | Default |
| --- | --- |
| Does a page’s timeline include items from its subpages? | No, only that page |
| Should existing OneNote or Notion content be imported? | No, start fresh |
| Is a web address and online hosting account already available? | No, set up during phase 1 |
