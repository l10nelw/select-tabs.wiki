## Reasons to do it
- You never use them.
- *Close Multiple Tabs* becomes redundant now that you can easily ***Select Tabs** > To the Left/Right* and then `Ctrl+W`.
- So that ***Select Tabs*** doesn't have to share the `S` access key with *Select All Tabs*.

## Instructions

### Set up userChrome.css

If you already have a working *userChrome.css* setup, skip this section.

1. Enter `about:config` in the address bar to access advanced preferences (you may be asked an "accept the risk" confirmation).
1. Search for the `toolkit.legacyUserProfileCustomizations.stylesheets` setting, which enables support for *userChrome.css*.
1. If the setting is not `true`, double-click it to toggle it.
1. Enter `about:support` in the address bar to find your profile folder. Open it.
1. In your profile folder, create a folder named `chrome`, and inside it create a plain text file named `userChrome.css`.

### In your userChrome.css file...
1. Add the following rule:
   ```
   /* Remove items from tab context menu */
   #context_closeTabOptions,
   #context_selectAllTabs
   { display: none !important; }
   ```
1. Save the file and Restart Firefox.