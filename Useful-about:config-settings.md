Here you can find some useful settings to change in `About:config` page.

The most relevant to note should be:
* **Enable the use of `userChrome.css` and `userContent.css`** -> `toolkit.legacyUserProfileCustomizations.stylesheets` to _true_

### Some Tab Mix Plus features
Most of the functions of TMP can be replaced with CSS or JS like [multi-row tabs](https://github.com/Izheil/Quantum-Nox-Firefox-Customizations/tree/master/Multirow%20and%20other%20functions/Multirow%20tabs), [keep the close button on tabs always visible](https://github.com/Izheil/Quantum-Nox-Firefox-Customizations/tree/master/CSS%20tweaks), [focus tab on hover](https://github.com/Izheil/Quantum-Nox-Firefox-Customizations/tree/master/Multirow%20and%20other%20functions/Other%20experimental%20features#Switch-to-tab-on-hoverucjs), and color-coding tabs when they are loaded, unloaded ([CSS Tweaks section](https://github.com/Izheil/Quantum-Nox-Firefox-Customizations/tree/master/CSS%20tweaks), inside `Tab-related-Tweaks.css`), or through extensions like [Tab Session Manager](https://addons.mozilla.org/es/firefox/addon/tab-session-manager/) and [Undo Closed Tab](https://addons.mozilla.org/en-US/firefox/addon/undoclosetabbutton/).
For the ones that can't, here are some `about:config` settings that fix a few of them:
* To keep FF open even after closing the last tab -> `browser.tabs.closeWindowWithLastTab` to _false_.
* To open a search result typed on the URL bar on a new tab -> `browser.urlbar.openintab` to _true_.
* To open a search result typed on the search bar on a new tab -> `browser.search.openintab` to _true_.
* To open bookmarks on a new tab instead of the current tab -> `browser.tabs.loadBookmarksInTabs` to <i>true</i>.
* To force popups on new tabs instead of windows -> `browser.link.open_newwindow.restriction` to _0_ (should be 2 by default).
* Open related tabs (the ones you open) as the last tab in the tab bar -> `browser.tabs.insertRelatedAfterCurrent` to _false_.

### Other features
* Disable "Enable remote debugging" prompt when accessing the browser developer tools -> `devtools.debugger.prompt-connection` to _false_
* Disable reader mode -> `reader.parse-on-load.enabled` to _false_
* Disable Pocket -> `extensions.pocket.enabled` to _false_
* Disable Media keys (the pause/stop/play buttons next to the volume controls when watching a video or audio, as well as pausing video/audio in firefox with media keys) -> `media.hardwaremediakeys.enabled` to _false_
* Disable service workers (used for website notifications mostly) -> `dom.serviceWorkers.enabled` to _false_
* Enable [ICC v4](https://cameratico.com/tools/web-browser-color-management-test/) color management -> `gfx.color_management.enablev4` to _true_
* Enable [color management](https://en.wikipedia.org/wiki/Color_management) everywhere -> `gfx.color_management.mode` to _true_
* Prevent "other bookmarks" folder to appear to the right when it's not empty -> `browser.toolbars.bookmarks.2h2020` to _false_
* Prevent bookmark folders in the bookmarks bar to close after opening a bookmark -> `browser.bookmarks.openInTabClosesMenu` to _false_
* Force enable "Recommended by Pocket" despite not having Pocket enabled, or not being in the supported regions for it (U.S., Canada, U.K. and Germany) to show -> `browser.newtabpage.activity-stream.feeds.system.topstories` to _true_ (You can disable it in the same manner setting it to false)

### Cache path
If you have an SSD and want to change the cache folders somewhere else, you should add these settings with the new path:
* `browser.cache.disk.parent_directory`
* `browser.cache.offline.parent_directory`

### Privacy
These are all telemetry related.
* `browser.ping-centre.telemetry` to _false_
* `toolkit.telemetry.archive.enabled` to _false_
* `toolkit.telemetry.bhrPing.enabled` to _false_
* `toolkit.telemetry.enabled` to _false_
* `toolkit.telemetry.server` to _""_ (By default is https://incoming.telemetry.mozilla.org)
* `toolkit.telemetry.firstShutdownPing.enabled` to _false_
* `toolkit.telemetry.newProfilePing.enabled` to _false_
* `toolkit.telemetry.reportingpolicy.firstRun` to _false_
* `toolkit.telemetry.shutdownPingSender.enabled` to _false_
* `toolkit.telemetry.unified` to _false_
* `toolkit.telemetry.updatePing.enabled` to _false_
* `extensions.experiments.enabled` to _false_
* `datareporting.healthreport.uploadEnabled` to _false_
* `browser.newtabpage.activity-stream.feeds.telemetry` to _false_
* `browser.newtabpage.activity-stream.telemetry` to _false_

### IA Features
* `browser.ml.chat.enabled` to _false_
* `browser.ml.chat.menu` to _false_
* `browser.ml.enable` to _false_
* `browser.ml.linkPreview.shift` to _false_