# bubble

Puts a small chat bubble on any site you are running locally. Whoever has the
link can type a change into it, and Claude Code makes that change in your
project. No approval step in between.

## Run it

Needs Node 20 or newer, Claude Code (`claude`, logged in) and `cloudflared`.

Start your site as usual, then in the same project folder:

```bash
npx github:mannasdev/bubble 3000
```

Nothing to clone or install: npx fetches bubble from GitHub into its own cache
and runs it. Bubble is a tool that runs next to your site, so it adds nothing
to your project's code. The first run takes a few seconds longer while npx
downloads it.

To use a fixed version instead of the latest commit, add a git tag or commit:
`npx github:mannasdev/bubble#<tag> 3000`.

### Or install the `bubble` command

To type just `bubble`, clone this repository once and link it:

```bash
cd bubble
npm link
```

## Use

```bash
bubble 3000
```

(or `npx github:mannasdev/bubble 3000` without installing)

`3000` is the port your site runs on. Bubble prints a link. Send it to your designer or client.
Stop with Ctrl+C.

| Option | What it does |
| --- | --- |
| `--host preview.example.com` | Use a fixed address on your Cloudflare domain. Remembered per project. |
| `--fresh` | Start a new conversation with Claude. |
| `--local` | Just for you: no public link. Opens the page with the bubble in your browser, so you can tell Claude Code things from the page yourself. |

### A link that never changes

Without `--host` the link is a temporary trycloudflare address that changes
each time bubble starts. For a fixed one:

1. Run `cloudflared tunnel login` once and pick your domain in the browser.
2. Run `bubble 3000 --host preview.yourdomain.com`.

Bubble creates a tunnel named `bubble` and points that name at it.

## What they see while Claude works

A small pointer labelled "Claude" glides to the thing they pointed at (or the
middle of the page), a status line says what is happening, and whatever
changes on the page is briefly outlined. When Claude is done the page
refreshes and the pointer lands on what changed. The pointer is a visual
effect: Claude edits files, it does not click on the page.

## Replying, and seeing what changed

Every answer from Claude has a Reply button. Replying quotes that answer, so
"a bit lighter please" is understood as being about it.

While Claude works, the bubble lists what it is doing ("Looked at
index.html", "Edited index.html"). Afterwards each answer has an "N changes"
button that opens the log, with what each edit replaced and what it put there.
The same steps are saved with the conversation in `.bubble/history.json`.

## Images and screenshots

They can add up to four images to a message: the Image button, pasting
(take a screenshot to the clipboard with Cmd+Shift+Ctrl+4, then Cmd+V in the
message box), or dragging files onto it. Claude looks at them with their
message, for things like "make this button look like this". Large photos are
scaled down first; PNG, JPEG, GIF and WebP up to 10 MB are accepted. The
images show in the chat, and are kept in your temporary folder, not in the
project.

## Draw

Next to Point there is Draw: drag a box over any part of the page. The box
stays on the page (and scrolls with it) until the message is sent, and Claude
is told where the box is, what sits inside it and the text inside it. Useful
for "this whole area" or a spot that is not one element.

## Goals on autopilot

For something bigger than one change, use the target button in the panel's
header and describe the outcome ("make the homepage ready for launch").
Claude looks at the whole page and the code and proposes 3 to 8 steps. They
can change, remove or add steps, then press Start autopilot: Claude works
through them one by one, each as its own change with its own Undo, checking
each against a screenshot of the whole page.

Progress shows as a bar at the top of the panel, a thin line on the launcher
when the panel is closed, and in your terminal. Pause lets the current step
finish and then waits; Stop skips what is left. Their own messages still go
first: they run before the next step. A step that fails pauses the goal, and
Resume tries it again. After a restart a goal waits, paused, instead of
carrying on by itself.

## Claude sees the page

With each message, bubble takes a screenshot of what they are looking at (cropped
to what they pointed at or drew, or else their screen) with a headless Chrome and
gives it to Claude. After a change it takes another one, so Claude can check
its work and fix what looks wrong before it answers. This adds a few seconds.

It uses Google Chrome (or Chromium, Edge, Brave, or Playwright's Chromium) if
one is installed; set `BUBBLE_CHROME` to choose one. Without one, bubble says
so at start and Claude works from the code alone. The screenshot opens your
dev server directly, without any login, so pages behind a login show what a
logged-out visitor sees. Screenshots are kept in your temporary folder, not
in the project.

The hidden copy is scrolled to where they were, so sticky headers, lazy images
and anything that appears as it scrolls into view look as they did for them.
It is still a fresh load, though: a carousel shows its first slide, and menus
or pop-ups they opened are closed. For those, a real screenshot pasted into the
message is exact.

## Undo

Every answer that changed files has an Undo button, and the clock button in
the panel's header opens Changes: every change Claude made, newest first,
with its edits and an Undo. Undo puts back only what that change did, and
leaves later edits alone. If a later change touched the same spot, it says
so and changes nothing; undo the later one first.

Bubble keeps its own snapshots in `.bubble/snapshots` (a hidden git
repository) so your project's git is never touched. Changes made before you
updated bubble cannot be undone this way; use git for those. After an undo,
Claude is told about it with the next message, so it does not assume its
change is still there.

## Moving it

Drag the launcher, or the open panel by its header, to any corner. It stays
there for that site.

## Pointing

Point picks either a thing on the page or the empty space between things.
Hovering a gap highlights the gap itself, so "add a section here" or "less
room here" means that exact spot. Claude is told what sits before and after
the space and how big it is.

## What they can and cannot ask for

They can ask for anything that is a change to the project's files: text,
layout, colours, new sections. Claude remembers the conversation, so "a bit
smaller than that" works. A new conversation starts after 12 quiet hours.

Claude cannot run commands, install packages, browse the web, read `.env`
files, or edit `package.json`, lock files, config files, dotfiles or
`scripts/`. If they ask for something that needs those, it tells them to ask
you. It also cannot use your connectors, hooks or plugins.

## Watching it live

The terminal you started bubble in is a live feed: their message and what they
pointed at, each file Claude looks at or edits (with what was replaced), and
Claude's answer, each with the time. While Claude is working, the last line
is a spinner saying what it is doing and for how long. The bubble shows the
same status with its own running timer.

## What you can see afterwards

- `.bubble/log.md` in the project: each request, Claude's reply and the files
  it changed.
- `git diff`: the changes themselves. Bubble never commits.

`.bubble/` is kept out of git through `.git/info/exclude`.

## The risk you are accepting

The link is the only lock. Anyone who has it can make Claude edit your
project's source, and source files in a web project run on your Mac, so treat
the link like a password and stop bubble when you are done. To cancel a link
that got out, delete `.bubble/key` and start bubble again.

## Tests

```bash
npm test
```
