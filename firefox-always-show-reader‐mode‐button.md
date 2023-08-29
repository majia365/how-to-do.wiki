firefox always show reader-mode-button
=======================================

go to the config page `about:config`, modifying config item `toolkit.legacyUserProfileCustomizations.stylesheets` to `true`;

go to the support page `about:support`, open user config folder, like `~/Library/Application Support/Firefox/Profiles/xyz`;

create a folder `chrome`, and create the `userChrome.css` file in this directory;

edit `userChrome.css`

```
#reader-mode-button { 
        display:  block !important; 
        visibility: visible !important;
}
```

exit firefox, reopen it, enjoy!
