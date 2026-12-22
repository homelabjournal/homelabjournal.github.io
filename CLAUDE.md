# Home Lab Journal

The blog at https://homelabjournal.com: a dad and his teenage son build a home lab, one phase at a time, with AI doing all the coding. MkDocs Material, published to GitHub Pages by `.github/workflows/publish.yml`.

**This repo is public.** Everything in it, including this file, drafts and commit messages, can be read by anyone.

## Hard rules

- **Faceless.** No names, faces, school, employer, town, or anything that identifies the family. "I" is the dad, "we" is the two of us, and he is "my son" (a teenager; no age). Say "30-odd years of coding", never anything about the dad's career.
- **Nothing that helps anyone into the house:** no IP addresses, open ports, real network or VLAN maps, Wi-Fi names, MAC or serial numbers, hostnames or domain names of home services, provider or council names, station names, or exact device models that pin the house down. Explain how and why, not our exact config.
- **Not hidden, not advertised.** The dad doesn't mind people working out it's him, so using his own accounts (for example his normal Reddit account) is fine. But never actively link or advertise the connection: no links from the blog to his personal GitHub, other projects or sites, and never link the private lab repo. The content rules above and below still apply in full, mainly to protect the house and his son.
- **Commits** use the blog identity set in this repo's git config: `Home Lab Journal <blog@homelabjournal.com>`. No session links or personal trailers in commit messages.
- **Honest about AI, from the start.** The plan was written with Claude; the code is written **with** Claude Code (Claude writes it, driven by our spec, feature requests and brainstorming, and we may tweak it); posts are drafted by Claude from our notes and edited by us. Say "with Claude", not "by Claude", for code from now on. Never imply we wrote the bulk of it by hand. **But AI is not the focus:** mention it briefly where it matters (usually one short paragraph, no "Built with Claude" headings), and keep the post about what we built and learned.
- **Only write what happened.** Draft from the facts we give you, and ask when unsure (who did what, how long it took, what broke). Don't invent anecdotes.
- **First person, plain British English,** friendly and specific. Short paragraphs, bold lead-ins, lists where they help.

## Publishing

- **Two or three posts a week while catching up** (spaced a day or two apart), then as things happen. Never more than one a day. New posts are `draft: true` until the dad says publish. Giving a day for a post he's read counts as publish: queue it for that day straight away. To queue one, give it a future `date` and remove `draft: true`: future-dated posts stay hidden (and out of the RSS feed), and the scheduled rebuilds (just after midnight, about 05:45 and about 08:10 UTC) publish them on their date. GitHub can run these hours late; if a post isn't up when it should be, start the Publish workflow by hand.
- **Instagram goes out with the blog.** Each post gets a carousel on @homelabjournal on the same day it publishes (five hashtags at most: Instagram's limit). The carousels themselves live outside this repo.
- Every post has `date`, `authors: [lab]`, `categories`, and a one-sentence `description` (for search results and link previews), plus a `<!-- more -->` after the opening paragraph.
- Run the privacy checklist in `README.md` before publishing.
- Check the build with `mkdocs build --strict` before pushing (`pip install -r requirements.txt`).

## Series order

Posts follow the order things were actually done:

1. Why we're building a home lab (published 27 Oct 2026)
2. Pi-hole on a 2012 Raspberry Pi (published 28 Oct 2026)
3. The kitchen dashboard on an iOS 12 iPad (published 1 Nov 2026)
4. Tidying up the NAS: locking it down, accounts, health checks, space, layout and backups (published 3 Nov 2026)
5. Photos: finding and removing 50,000 duplicates, then sorting 20 years of pictures by date (published 8 Nov 2026)
6. Documents: nearly 7,000 files from old drives down to about 540, named from their contents with OCR (published 12 Nov 2026)
7. The rack tidy, with before and after photos (published 14 Nov 2026)
8. Phase 0 wrap-up (published 27 Nov 2026): the lab poster (the public version from `build.py --public` in the lab repo; never the private one), how it builds itself, and how it grew. The dated public snapshots make the Instagram carousel. After this, an updated public poster goes in "Where it's up to" at the end of each phase
9. The old desktop PC brought back to life, and its new job as the Linux From Scratch machine (published 30 Nov 2026)
10. Linux From Scratch, the first OS on it (published 7 Dec)
11. The firewall, the first lab network and the Servers network (queued for Wed 23 Dec)
12. Then the firewall's rules as code, Home Assistant, the Pi cluster and the rest of the plan, as they happen

## Site features

- RSS: `feed_rss_created.xml` (mkdocs-rss-plugin).
- Visitor stats: Cloudflare Web Analytics, via `extra.cloudflare_analytics_token` and `overrides/main.html`. No cookies.
- Google Search Console is verified and has the sitemap. Bing Webmaster Tools too (imported from Google on 19 Dec 2026, sitemap included; it keeps reading through that link, so leave Bing's access to Search Console in place).
