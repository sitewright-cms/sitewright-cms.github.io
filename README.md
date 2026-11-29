# sitewright-cms.github.io

The SiteWright website, live at **https://sitewright-cms.github.io**.

The site is built and published by [SiteWright](https://github.com/sitewright-cms/sitewright) itself, through a git deploy target. Every deploy replaces the **`gh-pages`** branch with a single fresh commit of the built site, which GitHub Pages serves as it is (the commit carries a `.nojekyll`, so Jekyll stays out of it).

Edit the site in SiteWright, not here: a change committed to `gh-pages` by hand is overwritten by the next deploy.

Forms, the shop checkout and the booking widget on this site are a demo copy. They work in the browser, and nothing is sent anywhere.
