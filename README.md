# StremioSync invite links

The page behind StremioSync invite links, served by GitHub Pages at `https://t6fb3m59.github.io/stremiosync/`.

An invite link looks like `https://t6fb3m59.github.io/stremiosync/#<invite>`. Opening it hands the invite to Stremio Enhanced (`stremio:///?ss=<invite>`), and the StremioSync plugin joins the room. The tab then closes itself.

**The invite never leaves your device.** Browsers don't send the part after `#` to any server, so GitHub only sees that someone opened the page. The page loads nothing else and has no analytics: it is just the small HTML file [index.html](index.html). `og.png` is the picture chat apps show when an invite is pasted; the page itself never loads it. `f489683b1d5e2249602ee162f58bbe47.txt` is the page's [IndexNow](https://www.indexnow.org) key, which lets it ask search engines to crawl the page.

The page dresses up by the visitor's own date: winter from December 1 to January 6, Halloween from October 24 to 31, and April Fools on April 1. `?theme=normal`, `winter`, `halloween` or `april` picks one, and `?pulse=off` holds the splash line still; both go before the `#`, so they work with invites too.

Needs [Stremio Enhanced](https://github.com/REVENGE977/stremio-enhanced) with the [StremioSync plugin](https://github.com/t6fb3m59/stremiosync-plugin).
