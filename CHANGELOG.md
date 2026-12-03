# 17.1.126120116 - December 2026 (release)

- 🎉 Added support for history file **Views** and improved column filtering.

  Views display fault entries from multiple history files at once. Add a view data set to the **Views**
  section in either the **Resources** tree in the IBM Fault Analyzer activity bar or the **IBM Fault
  Analyzer** tree in the Zowe Explorer activity bar. Then open a member (the view name) to display its
  entries, or use **Open View** from the Command Palette.

  View-defined column layouts and initial fault entry selection criteria are applied automatically.
  Additionally, column filters now support text patterns and typed comparisons for numeric, hexadecimal,
  date, and time columns.

  See the **Filtering fault entries** section in the extension's README for more details.

- 🎉 Added initial support for the **Lookup** view.

  You can now search a bundled dataset for ABEND codes, message codes, or other information.
  User-defined messages are not yet searchable, but will be supported in a future update.

- 🎉 Added support for saving resized history file column widths.

  Saved widths are restored when reopening a history file. Double-clicking a column's resize handle will reset its width.
  Note that column widths are shared between all history files.

- 🎉 Added support for searching across tabs in the Fault Report view.

  Pressing `CTRL+F` now opens a **Find** popup, where you can search for text throughout the entire fault report.

- 🎉 Added editing support for the **User Name**, **User Title**, and **Lock Flag** values in the **Fault Entry Information** view.

- 🎉 Introduced shareable links for history files and fault reports.

  Copy history file links from the **Resources** tree in the IBM Fault Analyzer activity bar or the
  **IBM Fault Analyzer** tree in the Zowe Explorer activity bar. Copy fault report links from a
  fault entry's context menu in the history file view or from an open fault report's editor title bar.

  Clicking a shared link opens the corresponding history file or fault report in VS Code.

- 🐛 Fixed background and high-contrast outline issues in the **Fault Entry Information** view when the
  view is moved to a different VS Code container or loses focus.

# 17.1.26101408 - October 2026 (release)

- 🎉 Added a dedicated **IBM Fault Analyzer** activity bar with a **Resources** tree to display
  added history files, and a **Fault Entry Information** view to contain fault entry properties.

  Selecting a fault entry in a history file now displays its properties, including Lock status,
  ABEND information, Job and Data Set details. Editing capabilities for User Name, User Title,
  and Lock Flag are planned for a follow-up update.

  Note that the existing **IBM Fault Analyzer** tree remains available in the Zowe Explorer
  activity bar for convenience.

- 🎉 Added an experimental AI integration for the built-in VS Code Chat view.
  Enable it by setting `zfaultanalyzer.ai.enabled` to `true` and restart VS Code.

  This initial integration includes:
  - **MCP Server** with tools to allow LLMs to interact with history files, fault entries, and fault reports.
  - **Chat Participant** `@fault-analyzer` for questions about using the IBM Fault Analyzer extension.
  - **Context Contributors** for attaching recently used history files and fault entries to the Chat session,
    or automatically including context from the active history file or fault report tab.

    **Important**: Context Contributors require VS Code Insiders and an Insiders-enabled `.vsix` file.
    See the extension's README for more information.

# 16.1.426091513 - September 2026 (release)

- 🎉 Added support for unlocking a locked fault entry when a move or delete operation fails.

# 16.1.426081911 - August 2026 (release)

- 🎉 Added a new **Refresh** button to the history file view that lets you refresh fault entries
  without having to close and reopen the history file.
- 🎉 Added new **Copy** and **Move** buttons to the history file view that let you copy or move
  fault entries between history files.
- 🎉 Added a new **Delete** context menu action for fault entries in the history file view.
- ✨ Improved the **Open Fault Report** Command Palette wizard with a new **Back** button
  in the title area that lets you return to the previous step without having to restart the workflow.
- 🛠️ Raised the minimum supported VS Code version to 1.108.0.

# 16.1.426071615 - July 2026 (release)

- 🗑️ Removed the **Manage Profile** context menu item from the IBM Fault Analyzer tree.  
  Although it was intended to provide a convenient way to manage Zowe profiles directly from the tree,
  its integration with Zowe Explorer was not reliable enough in its current state.
- 🎨 Refreshed the look & feel with updated icons for editor tabs and tree items.
- 🎉 Added support for reordering history file columns by dragging & dropping them in the **Columns** dropdown menu.
- 🎉 Added support for creating new history files via the **Create History File** Command Palette wizard.
- ✨ Redesigned the **Open History File** Command Palette wizard to show the configured
  default history file, pinned history files, and the 10 most recently used history files.
- ✨ Redesigned the **Open Fault Report** Command Palette wizard to show all entries
  from the selected history file, plus the 10 most recently used fault entry IDs.

  Both wizards now validate the selected history file or fault entry before attempting to open it.

# 16.1.426060911 - June 2026 (release)

- Added **Manage Zowe Profile** and **Configure ADFzCC connection** actions to the context menu
  of the root connection items in the IBM Fault Analyzer tree, making it easier to access
  the Zowe profile and its associated ADFzCC connection.
- 🧪 Added an experimental **Pinned History Files** setting that lets you pin history files
  for a Zowe profile so they always appear in the IBM Fault Analyzer tree.
  This is especially useful when distributing base settings to a group of users.

  ```json
  "zfaultanalyzer.pinnedHistoryFiles": {
    "profileName": [
      "HISTORY.FILE.ONE",
      "HISTORY.FILE.TWO"
    ]
  }
  ```

  This experimental setting supports diagnostics for reporting invalid profiles and history file names,
  and completion for profile names.

- Removed the **Clear tree storage** Command Palette command.  
  This command was intended for development/debugging only and is no longer exposed to users.

# 16.1.326042215 - April 2026 (release)

- Fixed a Fault Report loading error when the `IDIOPTS` option `PrintInactiveCOBOL` is present.
- Fixed a client-side parsing issue that prevented certain Japanese Fault Reports from opening.
- Fixed character alignment issues in Japanese Fault Reports by correctly handling IBM-939 shift bytes (SO/SI)
  during decoding. Rendering may still depend on the font used by the client.
- Renamed command palette item **Add History File** to **Open History File**.
- Renamed context menu item **Add History File** to **Open History File**.

# 16.1.326040713 - April 2026 (release)

- Added support for custom fault entry analysis options via the **IBM Fault Analyzer** > **Analysis Options** setting.
- Added support for the Fault Report **User** tab to display additional user-provided content.
- Improved Fault Report usability and readability through UI and interaction enhancements:
  - Moved section folding controls into a dedicated column to improve navigation.
  - Simplified the layout by removing unnecessary collapsible sections and heading separators.
  - Added highlighting for headings and errors.
  - Added a loading spinner to clarify the report loading state.
  - Enhanced text selection behavior by trimming whitespace where possible.

# 16.1.326030310 - March 2026 (release)

- Improved multi-step Command Palette workflows by adding visible step counts and in-place progress
  indication while performing background validation of user input, avoiding shifting focus from the
  Command Palette to a progress notification.

### Requirements

- Changed the minimum supported Zowe Explorer version to 3.2.0 to improve compatibility.
- Raised the minimum supported VS Code version to 1.101.0.

# 16.1.226011417 - January 2026 (release)

- No user-facing changes.  
  This release focuses on internal refactors to improve and consolidate the extension's quality.

# 16.1.225110416 (release)

### History File

- Added the ability to reset the visible columns to their original configuration.
- Added filtering support for textual columns.  
  You can now specify a single text filter to perform a case-insensitive match on each column's content.
- Improved table rendering performance.  
  Extremely large history files can now be displayed without any UI lag.

# 16.1.225101614 (release)

### History File

- Enabled selecting and resizing visible columns (closes [fa-vs-code-extension#2][issue-2]).  
  Per-column filtering is currently WIP.
- Fixed highlighting of the focused row when the Fault Entries' sort order changes.

### Fault Report

- Added hyperlinks to data set names to make it easier to open them using IBM File Manager, if installed.
- Improved navigation to an Event from the Event Summary section.  
  The event details are now immediately visible on screen, without requiring any manual scrolling.

### Other

- Sorted Zowe profile selection by last used, aligning the Command Palette behavior with other extensions.
- Improved the overall presentation and consistency of UI elements in custom editors.

# 16.1.125082220 (release)

- Improved synchronization between the History Files tree and available ADFzCC connections.  
  Connections for Zowe profiles that no longer exist are no longer shown.
- Skipped parsing CICS trace diagram data since trace diagrams are currently unsupported,
  preventing unintended information from being displayed in the Fault Report.

# 16.1.125072314 (release)

- Added support for pass tokens (e.g., for Multi-factor Authentication).
- Added Japanese language support for resources such as Fault Reports.  
  The resource language can be selected via the **IBM Fault Analyzer** > **Language** setting.

# 16.1.25061109 (release)

- Increased the minimum required Zowe Explorer version to `3.1.0`.

# 16.1.25032015 (release)

- No changes.

# 16.1.25021416 (pre-release)

- Updated the product's icon.

# 16.1.25013008 (pre-release)

- Enabled the basic find widget for the history file webview.
- Cleaned up the extension's code.

# 16.1.24121614 (pre-release)

- Fixed an issue where clicking the 'Add history file' button on the Fault Analyzer tree
  (visible only with an empty tree) provided no feedback.
- Improved protocol APIs to deliver better performance and reliability.

[issue-2]: https://github.com/IBM/fa-vs-code-extension/issues/2
