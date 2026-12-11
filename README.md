# StremioSync home page

The home page of [StremioSync](https://github.com/t6fb3m59/stremiosync-plugin), watch parties for Stremio, served by GitHub Pages at `https://t6fb3m59.github.io/stremiosync/`. It is also where invite links lead.

**Invite links.** An invite link looks like `https://t6fb3m59.github.io/stremiosync/#<invite>`. Opening it hands the invite to Stremio Enhanced (`stremio:///?ss=<invite>`), and the StremioSync plugin joins the room. The tab then closes itself.

**The invite never leaves your device.** Browsers don't send the part after `#` to any server, so GitHub only sees that someone opened the page. The page loads nothing else and has no analytics: it is just the one HTML file [index.html](index.html).

**Other files.** `og.png` is the picture chat apps show when the page or an invite is pasted; the page itself never loads it. `f489683b1d5e2249602ee162f58bbe47.txt` is the page's [IndexNow](https://www.indexnow.org) key, which lets it ask search engines to crawl the page.

Needs [Stremio Enhanced](https://github.com/REVENGE977/stremio-enhanced) with the [StremioSync plugin](https://github.com/t6fb3m59/stremiosync-plugin).
