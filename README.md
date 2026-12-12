# Chromeish Fox

Chrome-inspired vertical tabs for Firefox on macOS. Fit more tabs in the sidebar, keep the navigation buttons above the page, and reveal tab titles on hover. Each theme is a single `userChrome.css` file that styles Firefox's built-in sidebar.

| [Firefox Gray](firefox-gray/userChrome.css) | [Chrome Pink](chrome-pink/userChrome.css) |
| --- | --- |
| ![Firefox Gray with a neutral gray sidebar and a white selected tab](images/firefox-gray.png) | ![Chrome Pink with a blush sidebar and a pale pink toolbar](images/chrome-pink.png) |

Both themes share the same layout and behavior. Pick **Firefox Gray** for a neutral sidebar or **Chrome Pink** for a warmer one. The palettes apply in light mode. Dark, private, and high-contrast windows keep Firefox's colors.

## Before and after

Both screenshots show the same 22 tabs in a 1,180 × 765 window on macOS. The fresh Firefox 162 profile uses Mozilla's default theme with vertical tabs enabled and no custom CSS. With Firefox Gray, the rows shrink from about 41 to 32 pixels and the bottom tools disappear, leaving room for six more full rows.

| Stock Firefox · 14 full rows | Firefox Gray · 20 full rows |
| --- | --- |
| ![Firefox with the default theme, vertical tabs and the built-in sidebar tools](images/before.png) | ![Firefox Gray showing 20 full tab rows in the same window](images/after.png) |

Both color options keep Firefox's **+ New Tab** row and show the scrollbar on hover.

- **Pinned open** — Back, Forward, Reload, and the address bar sit above the page. The toolbar curves into the sidebar at the top and the page edge stays square below it.
- **Collapsed** — Hover over the icons to open the sidebar over the page. The icons stay put as titles fade in. Move back to the page to collapse it, or click the sidebar button to keep it open. The fade respects Reduce Motion.

## Files

```text
chromeish-fox/
|-- README.md
|-- firefox-gray/
|   `-- userChrome.css
|-- chrome-pink/
|   `-- userChrome.css
`-- images/
    |-- before.png
    |-- after.png
    |-- firefox-gray.png
    `-- chrome-pink.png
```

## Install on macOS

Tested with Firefox 162 on macOS. Start in the Firefox profile you use every day.

1. **Enable custom CSS.** Open `about:config` in the address bar and accept the warning if prompted. Search for `toolkit.legacyUserProfileCustomizations.stylesheets` and set it to `true`.
2. **Find your profile.** Open `about:support`. Under **Application Basics**, find **Profile Folder** and click **Show in Finder**.
3. **Copy one stylesheet.** Inside the profile folder, create a lowercase `chrome` folder if needed. If it already contains a `userChrome.css`, back it up first. Copy the file from either `firefox-gray/` or `chrome-pink/` into `chrome/`. The finished path should be `<profile>/chrome/userChrome.css`.
4. **Restart Firefox.** Quit completely with **⌘Q**, then reopen Firefox.
5. **Turn on vertical tabs.** If you still have horizontal tabs, Control-click the toolbar and select **Turn on Vertical Tabs**. Keep the sidebar on the left to match the screenshots.

### Match the previews

For the split toolbar, pin the sidebar open on the left and drag its edge to resize it. The divider and navigation buttons follow automatically. The previews use **240 px**. The split layout applies in windows at least 1,000 px wide with the standard toolbar arrangement. On older builds without CSS anchor sizing, set `--rail-width` in the stylesheet to match the sidebar and restart Firefox.

For the hover drawer, Control-click the **sidebar button in the top toolbar**, choose **Customize Sidebar**, and enable **Expand sidebar on hover**. Set `sidebar.animation.expand-on-hover.delay-duration-ms` to `75` in `about:config` for the faster response. Collapse the sidebar with the toolbar button and hover over a tab icon to try it.

## Switch or remove

- **Switch colors** by replacing the installed `userChrome.css` with the other theme’s file and restarting Firefox.
- **Remove the theme** by renaming the installed file to `userChrome.css.disabled` or restoring your backup, then restarting Firefox. Reset the hover delay in `about:config` if you changed it.

Firefox updates can change the interface that these styles target. If a layout breaks after an update, disabling the stylesheet restores Firefox’s own styling.
