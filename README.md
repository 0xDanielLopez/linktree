# linktree

Source for https://daniel.tools/, my link-in-bio page.

It is a single static page: plain HTML and CSS, no build step and no JavaScript framework. The only script tag is a JSON-LD block for structured data. The font loads from Google Fonts. The icons are inline SVG from Font Awesome Free (CC BY 4.0).

The page links to my CV, GitHub, X, LinkedIn, VirusTotal, abuse.ch and my two projects, phishunt and TweetFeed.

I started this page from the linktree template by John Emerson (https://github.com/johnggli/linktree). That project uses the MIT license. LICENSE.md keeps the original copyright notice.

Hosting: GitHub Pages serves the `main` branch from the repository root. The `CNAME` file sets the custom domain `daniel.tools`, and Cloudflare sits in front as DNS and CDN.

License: see `LICENSE.md`. The Karla font files in `fonts/` are under the SIL Open Font License 1.1 (`fonts/OFL.txt`).
