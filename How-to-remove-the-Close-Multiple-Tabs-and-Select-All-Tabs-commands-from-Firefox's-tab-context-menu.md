## Reasoning
- You never use them.
- *Close Multiple Tabs* becomes redundant now that you can easily select tabs to the left/right and Ctrl+W.
- So that **Select Tabs** doesn't have to share the **S** access key with *Select All Tabs*.

## Instructions

If you already have a working *userChrome.css* setup, skip to near the end.

1. Enter `about:config` in the address bar to access advanced preferences (you may be asked an "accept the risk" confirmation).
1. Search for the `toolkit.legacyUserProfileCustomizations.stylesheets` setting, which enables support for *userChrome.css*.
1. If the setting is not `true`, double-click it to toggle it.
1. Enter `about:support` in the address bar to find your profile folder. Open it.
1. In your profile folder, create a folder named `chrome`, and inside it create a plain text file named `userChrome.css`.
1. In your *userChrome.css*, add the following and save:
   ```
   /* Remove items from tab context menu */
   #context_closeTabOptions,
   #context_selectAllTabs
   { display: none !important; }
   ```
1. Restart Firefox.