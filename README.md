# Delete Session & Recycle Bin

Adds a **Delete session** action to DeepSeek Harness. Deleted sessions go to a local recycle bin and can be restored before they are removed permanently.

The built-in session menu has **Pin**, **Rename**, **Fork** and **Archive**. Archive moves a session to the archive list; the session is still there. This plugin adds **Delete session**: the session leaves the sidebar and its files move to the recycle bin. The bin keeps sessions for 15 days by default, and the period can be set to 7, 15 or 30 days in Settings. While a session is in the bin, **Settings → Recycle bin** can restore it. **Delete** and **Empty recycle bin** remove its files immediately. The button above the workspace list deletes several sessions at once.

[中文说明 →](README.zh.md)

## Screenshots

**Delete session** is at the end of the row menu, directly below **Archive** in 0.3.0. The hover button on a row does the same thing. The trash button above the workspace list deletes several sessions:

![Left: the bulk delete button above the workspace list. Right: the row menu with Delete session in red at the end.](images/01-entries.png)

The bulk delete button opens a picker with every session:

![The bulk delete picker with three of ten sessions selected.](images/05-picker.png)

Both delete paths ask for confirmation first. Checking **Don't ask again** skips later confirmations; the switch in Settings turns them back on:

![The confirmation dialog for deleting three sessions.](images/02-confirm.png)

**Settings → Recycle bin** shows the deleted sessions:

![The recycle bin table with three sessions selected.](images/03-trash.png)

The **Keep for** period applies to the whole bin, 15 days by default. It asks for confirmation only if shortening it would delete some sessions immediately:

![The Keep for menu with 7, 15 and 30 days.](images/06-keep.png)

## Features

- Deleting moves the session log and the session's own cache into the bin. Restoring puts both back, including the title and working directory.
- A deleted row disappears from the sidebar immediately; no restart is needed.
- If you delete the session that is open, the main view switches to a new empty session in the same workspace.
- Delete is available from the row menu, the hover button on a row, and the button above the workspace list.
- Several sessions can be restored or permanently deleted at once from the recycle bin.
- The interface follows the app language: Chinese or English.
- The restore message says whether the row is visible in the sidebar again. If it will only appear after a restart, the message says so.

## Install

Requires the **DeepSeek Harness desktop app** (`desktop` profile). Tested on Windows with **0.3.0-rc.2**, with a fallback for the **0.2.x** menu and settings interfaces; an earlier release ran on **0.2.1-rc.2**. macOS, Linux and other versions are untested.

### Install with an agent

Tell the agent inside DSH:

> Install this plugin for me: `github:cckbc/dsh-session-recycle-bin`

The agent installs it through the plugin-manager tool and asks for permission when it needs it.

### From the Plugins page

1. Open **Plugins** in the DSH sidebar and choose **Add plugin**.
2. Enter the source `github:cckbc/dsh-session-recycle-bin`.
3. Press **Install**, then **Enable now**. A newly installed bundle starts disabled. After that, quit the app completely and open it again.

### From the command line (CLI / Web profiles)

```sh
dsh plugin --profile web add github:cckbc/dsh-session-recycle-bin
# pinning a version is safer: dsh plugin --profile web add github:cckbc/dsh-session-recycle-bin#<commit-sha>
```

The desktop profile is managed by the app, so use the Plugins page for it.

### From a local directory

```sh
git clone https://github.com/cckbc/dsh-session-recycle-bin.git
```

Clone it to a directory you plan to keep. Then open **Plugins**, choose **Add plugin** and enter the absolute path of that directory.

> A local-path install is a `link:` dependency. The profile's `node_modules/@cckbc/dsh-session-recycle-bin` points to that directory. Moving or deleting it breaks the plugin.

### Upgrading and uninstalling

The app's UI says plugins do not update automatically. To upgrade, uninstall the old version and install the new one. Local directory installs are the exception: run `git pull`, then reopen the app.

To uninstall, disable or remove the plugin on the Plugins page. Sessions that are still in the recycle bin remain in `<DSH_HOME>/dsh-trash/`.

## Problems and limits

- The plugin depends on app internals. DSH has no public delete API for plugins, so the plugin edits the workspace's session records, the sidebar list and the settings navigation directly. Since 0.3.0, the menu item and settings icon use the app's shared menu and settings icon slots; older versions use the legacy slot and DOM changes. These interfaces are undocumented, so a DSH update can break the plugin. Delete or restore may then fail or do nothing; the session logs stay on disk.
- **Delete** and **Empty recycle bin** remove files permanently. There is no OS recycle bin and no undo. Keep a copy of anything important.
- Attachments (`<DSH_HOME>/attachments`), AgentTeams working directories and similar derived data are not moved or deleted with the session.
- DSH can leave `dsh-*` directories in `%TEMP%`. The `dsh-workspace-changes-*` directories hold the snapshots used by the changed-files card. A normal quit removes them; a crash, a forced kill or a power-off can leave them behind. This plugin does not touch them. To reclaim the space, quit DSH from the tray menu and delete `dsh-*` from `%TEMP%`. The old change diffs are lost; conversations are not. Adding large untracked files to `.gitignore` keeps later snapshots smaller.
- A cold session whose log has no working directory is skipped by the app's session list, so a restart will not show it either. The restore message says so.
- Restoring a session does not restore whether it was pinned or archived. The bin keeps sessions for 15 days by default; the period can be set to 7, 15 or 30 days in **Settings → Recycle bin**. The value applies to every entry. When it is shortened, the plugin asks first only if some entries would be deleted immediately.
- The running app keeps its session list in memory. The plugin writes the hidden list and `workspace.json` on disk, but the running app does not rebuild its list until the next launch.
- Tested on the Windows desktop app only: 0.3.0-rc.2 and the 0.2.x compatibility path. macOS and Linux are untested.
- A duplicated session id is moved only once. Delete looks for the workspace directory under `<DSH_HOME>/sessions/` that contains the id and uses the first match. If the same id exists in two workspaces, the second copy is left in place. The id is removed from every workspace record so it does not appear as an empty row after a restart.

## License

[MIT](LICENSE).
