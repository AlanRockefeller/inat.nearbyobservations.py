# Genus Proximity Finder for iNaturalist — Browser Extension version 1.3.1

Ever been on an iNaturalist observation page and wondered what else is around from the same genus?   This browser extension makes it easy to check - I like to use it to see what other people have identified nearby observations as, or if someone gives you an ID, find nearby observations that it also might apply to.


## What it does

Basically, when you're looking at an observation on iNaturalist, this extension adds a button. Click it, and it'll try its best to figure out the genus (or a higher taxonomic group if genus is tricky) of that observation. Then it'll open up a new iNaturalist search page showing you other observations of that same genus within a 10 km radius. Super useful for finding related species or just exploring what else is nearby.

![Screenshot](screenshot.jpg)

## How to Install

### Firefox (140 or newer)

1.  Open the [latest release](https://github.com/AlanRockefeller/inat.nearbyobservations.py/releases/latest) in Firefox.
2.  Under **Assets**, click the file ending in `.xpi` and let Firefox install it. Mozilla has signed it, so it stays installed when Firefox restarts.

### Chrome (or Edge / Brave)

1.  **Download/Clone:** Get the extension files onto your computer.
2.  **Open Extension Management:** Go to `chrome://extensions/`
3.  **Enable Developer Mode:** Toggle the "Developer mode" switch in the top right.
4.  **Load Unpacked:** Click the "Load unpacked" button in the top left and select the `browser-extension` folder.

Your extension should now be active! There's more detail in [`browser-extension/README.md`](browser-extension/README.md).

There's also a command-line version in [`command-line/`](command-line/README.md) that prints the same search URLs.

## How to Use It

1.  Navigate to any observation page on [iNaturalist.org] - for example https://www.inaturalist.org/observations/313200882.
2.  Look for a green button that says **"🔍 Find Nearby"**. It usually pops up near the top of the page.
3.  Click that button!
4.  A new tab will open showing you iNaturalist observations of the same genus nearby. 


If the observation is identified to species level, the extension tries to find and use the genus for the search. If the observation is identified as a higher level taxon, it'll show nearby observations of that taxon.



--Alan Rockefeller
November 10, 2025
