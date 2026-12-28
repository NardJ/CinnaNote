# CinnaNote

**Markdown sticky notes and checklists for the Cinnamon desktop.**

Click a checkbox to complete a task. Click the text to edit the Markdown. Each note has its own appearance and lives in a local `.md` file that you can open in your favorite text editor.

| Compact checklist | Dark note with a scrollbar |
| --- | --- |
| ![A yellow note with tasks for today and tomorrow](examples/compact.png) | ![A dark project checklist with one completed task and a vertical scrollbar](examples/dark.png) |

*Examples rendered with Pango and Cairo. The appearance may vary with your fonts and display scaling.*

[Install](#install) · [Write your first note](#write-your-first-note) · [Settings](#settings) · [Update](#update) · [Restore a note](#restore-a-note)

## Install

CinnaNote 1.4 is designed for **Linux Mint with Cinnamon 6.x**. The installer checks for Python 3, PyGObject and GTK 3.

1. On GitHub, choose **Code → Download ZIP** and extract the archive.
2. Open a terminal in the folder containing `install.sh`.
3. Run the installer as your regular user, without `sudo`.

   ```bash
   bash install.sh
   ```

4. Open **System Settings → Desklets → Manage**, select **CinnaNote** and click **+**. Repeat this step to add more notes.

If CinnaNote is missing from the list, reopen the Desklets window. If necessary, sign out and back in.

## Write your first note

Click **Click to write…** on the desktop and paste this example into the editor.

```markdown
# Today
- [ ] Pick up groceries
- [ ] Finish the shopping list for Saturday’s birthday party
- [x] Water the plants

## Tomorrow
- [ ] Sort vacation photos
- [ ] Make plans for the weekend

> Remember to bring the bike key.
```

Choose **Save** to return to the desktop. Clicking a checkbox saves the change immediately. To move the note, drag it by the inside margin.

<details>
<summary>Markdown support and keyboard shortcuts</summary>

CinnaNote supports six heading levels, lists, task checkboxes, **bold**, *italic*, ~~strikethrough~~, quotes, horizontal rules, inline code and fenced code blocks. Each line break in the file starts a new line on the desktop.

| Shortcut | Editor action |
| --- | --- |
| `Ctrl+B` / `Ctrl+I` | Apply bold or italic formatting |
| `Ctrl+T` | Turn the current line into a task |
| `Enter` / `Shift+Enter` | Continue the list or insert a plain line break |
| `Ctrl+Z` / `Ctrl+Shift+Z` | Undo or redo |
| `Ctrl+S` | Save and keep editing |
| `Ctrl+Enter` | Save and close |
| `Esc` | Close the editor and prompt if there are unsaved changes |

Links appear as underlined text. HTML, images, tables and complex nested Markdown have no special rendering.

</details>

## Settings

Right-click a note and choose **Configure**. Each note has its own settings. The **Text** tab controls how the note looks on your desktop.

| Tab | What you can change |
| --- | --- |
| **Note** | Read-only mode, line wrapping, completed task styling, width, automatic or fixed height and scrolling |
| **Paper** | Background color, transparency, corner radius, margins and border |
| **Text** | Font, size, color, transparency, checkbox color, line spacing and text shadow |

For text directly on your wallpaper, set **Paper transparency** to **100%** and **Border width** to **0 px**. Paper, border and text each have a separate transparency setting. A subtle text shadow can improve readability on a busy background.

Enable **Read-only** to prevent both text edits and checkbox changes.

### Automatic height

Turn on **Note → Dimensions → Automatic height** to make the note grow and shrink with its contents. CinnaNote measures the rendered text, including wrapped lines, checkboxes and shadows, then adds your top and bottom margins. Leading and trailing blank lines stay in the file without adding height.

| Fixed height | Automatic height |
| --- | --- |
| ![Only the first line of a long task fits in this fixed-height note](examples/fixed.png) | ![The same note expands to show the full task and a completed task below it](examples/auto.png) |

Turn off **Automatic height** to return to your previous fixed height. If the note would be taller than your screen, you can still scroll through it.

<details>
<summary>Recreate the compact checklist</summary>

Set the width to **360 px**, turn on **Automatic height** and choose **Sans 10 pt**. Leave **Font size** at **0** to use the size from the font picker. Under **Paper → Margins**, enable **Set each margin separately**.

| Setting | Value |
| --- | ---: |
| Left / Right | 12 / 14 px |
| Top / Bottom | 8 / 10 px |
| Text → Line spacing → Between lines and tasks | 1 px |
| Within wrapped lines | −1 px |
| Extra space per blank line | 6 px |

Negative spacing brings lines closer together. Adjust **Within wrapped lines** to tighten a long task while keeping separate tasks easy to distinguish.

</details>

<details>
<summary>Choose a scroll mode</summary>

Under **Note → Scrolling**, choose how to navigate text that extends beyond the note.

| Scroll mode | How it works |
| --- | --- |
| Show scrollbars on hover | Scrollbars appear as needed when the pointer is over the note. |
| Show scrollbars on overflow | Scrollbars stay visible while the content exceeds the available space. |
| Scroll at the edges | Move the pointer toward an edge to scroll and back to the center to stop. |
| Follow the pointer | Move the pointer up and down or across the note to select the visible area. |
| Mouse wheel or touchpad only | Scroll without visible bars. |

The mouse wheel and touchpad work in every mode. To scroll horizontally, turn off **Wrap long lines** and hold **Shift** while scrolling.

</details>

## Update

> [!IMPORTANT]
> Save your changes and **keep your existing notes on the desktop**. Cinnamon may assign a new instance ID when you remove and re-add a desklet. Your appearance settings are tied to that ID.

1. Close the editor and settings window.
2. Extract the new release and run `bash install.sh` from its folder.
3. Sign out and back in once to load the updated code.

Before updating, the installer backs up existing notes, file associations, settings and program files. It verifies the note copies and prints the backup location in the terminal.

**Upgrading from the Dutch edition?** Use the same steps. CinnaNote keeps your original note filenames, text and settings. It can also open backups made by the Dutch edition.

## Restore a note

If a desklet shows the wrong note, right-click it and choose **Open or restore note…**. Identify the note by its first line and modification date.

- Choose **Open** to associate an existing note with this desklet.
- Choose **Restore as copy** to open a backup in a new editable file. The current file and the backup both stay intact.

These actions recover the content. If Cinnamon assigned a new instance ID, the old appearance settings do not automatically transfer to it.

### Local files

Right-click a note and choose **Open notes folder**. The default location is `~/.local/share/cinnanote/`. If you have set `XDG_DATA_HOME`, CinnaNote uses `$XDG_DATA_HOME/cinnanote/`.

| File or folder | Contents |
| --- | --- |
| `note-*.md` | Markdown text and checkbox states in UTF-8 |
| `bindings/` | File associations for individual desklets |
| `backups/` | Local backups grouped by update |

Earlier installations may still use `notitie-*.md` and `koppelingen/`. Leave these names in place.

CinnaNote reloads files saved by an external editor. If you edit the same note in two places, the built-in editor checks for newer changes before saving.

### Uninstall

Remove the desklets from the desktop and delete the program folder `~/.local/share/cinnamon/desklets/cinnanote@nard/`. If you have set `XDG_DATA_HOME`, the program folder is `$XDG_DATA_HOME/cinnamon/desklets/cinnanote@nard/`. Your notes and backups remain in their separate data folder.

## Development and tests

The desklet uses Cinnamon JavaScript, Pango and Cairo. Python handles the GTK editor, file associations and recovery. Only the JavaScript tests require Node.js.

Run the tests from the project root.

```bash
node tests/check.js
node tests/desktop.js
/usr/bin/python3 -B tests/check.py
/usr/bin/python3 -B tests/storage_test.py
```

The tests cover Markdown, checkboxes, sizing, file storage and recovery. The desktop test simulates Cinnamon. Integration with a live Cinnamon session remains unverified.

CinnaNote is designed for short notes of up to 256 KiB, 2,500 lines and 8,192 UTF-16 code units per line.
