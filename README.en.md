# JSON Editor (dsh-json-editor)

A JSON editor in the DSH sidebar. Edit, format, validate and browse JSON as a tree — you see validity as you type, and content is saved locally.

## Installation

### Option 1: Search & install in dsh-market (recommended)

If you already have the **dsh-market** plugin installed and configured, this is the easiest way:

1. Open DSH's **Plugins** page and go to **dsh-market** (the **Discover** tab).
2. Type the plugin name **JSON Editor** (or `dsh-json-editor`) in the search box.
3. Find the matching card, click **Install**, and confirm the source shown in the dialog.
4. Once installed, open **JSON Editor** from the left sidebar.

> If the Discover tab has no plugin index yet, add one first: **Plugins** page → **Experimental plugins** → turn on **Custom plugin index** → **Discover** tab (next to **Installed**) → **Add index source**, then enter:
> ```
> https://gougou1993.github.io/gougou1993-dsh-plugin-index-repo/index.json
> ```
> An index source belongs to the current profile. Only use URLs you trust; the confirmation dialog shows the version's source (npm package and registry).

### Option 2: Command line (CLI / source environment)

If you run DSH from the command line, install it as a bundle into a profile (pnpm does the work under the hood):

```sh
dsh plugin --profile desktop add @oakzhong/dsh-json-editor
```

- Replace `desktop` with your profile name.
- Then start with `dsh --profile desktop`; uninstall with `dsh plugin --profile desktop remove @oakzhong/dsh-json-editor`.

> Requires Node.js 24.22.3+ and DSH 0.2.x. The package declares `dsh.bundle`, so installation adds it to the profile's bundle list automatically.

## What you can do

- **Validate as you type**: shows valid / invalid / empty in real time, with the parser's own error to help locate the problem.
- **Format / minify**: one-click 2-space pretty print, or collapse to a single line.
- **Tree view**: switch to a collapsible, color-coded tree — arrays show length, objects show key count.
- **File exchange**: import from a local `.json` file, or export the current content as `data.json`.
- **Copy / sample / clear**: copy content, load a sample, or clear (with confirmation).
- **Stats & auto-save**: character and key counts at the bottom; content saves locally and survives refresh/restart.

## Getting started

1. Open **JSON Editor** from the DSH left sidebar.
2. Paste or type JSON in the editor — validity shows instantly at the top.
3. Click **Format** to tidy it up, or switch to the **Tree** tab to browse the structure.
4. Use **Import / Export** to exchange data with local files.

> Everything is saved in the browser automatically — no manual save needed.
