---
title: Your New Website Looks Great. Google Can't Find It.
seoTitle: "Website Redesign SEO: Keep Your Rankings | Digitful"
description: >-
  A redesign can wipe out the Google rankings your old pages earned. Here is how
  a redirect map, one change at a time and a launch checklist protect them.
excerpt: >-
  Most redesigns that lose rankings skip one dull spreadsheet. Map every old
  address to its new home, avoid the homepage shortcut and know what a normal
  dip looks like.
publishDate: 2026-12-15
category: SEO
tags:
  - website redesign
  - site migration
  - redirects
  - technical SEO
readingTime: 5 min read
draft: false
cta:
  heading: Planning a redesign, or already seeing the drop?
  label: Request An SEO Visibility Review
  href: /contact/?service=seo
  text: >-
    We'll check your redirect map, the pages that carry your rankings and what
    Search Console shows since launch, then tell you what to fix first.
faqs:
  - question: Will my rankings dip even if I do the redesign right?
    answer: >-
      Probably a little, for a few weeks. A clean migration keeps the dip
      shallow and short.
  - question: Do I need redirects if my URLs don't change?
    answer: >-
      No. If every address stays the same, there is nothing to forward. Do check
      that titles, page text and internal links survived the rebuild, because
      those can go missing too.
  - question: Can I remove the redirects after a few months?
    answer: >-
      Google suggests keeping them for at least a year. Old bookmarks and links
      from other sites keep using the old addresses for much longer, so there is
      little reason to switch them off.
---
You spent four months on the redesign. The fonts are lovely. The photos finally look like your business. Launch day goes well, and then, about two weeks later, the phone gets quieter.

Nothing looks broken. The site loads and the forms work. But the pages Google knew are gone, and the pages that replaced them are strangers. To a search engine, a redesign can look a lot like a brand new site that happens to live at your old address.

This happens to careful businesses with good agencies. It usually comes down to one missing spreadsheet and a few choices made late on a Friday.

## What a redesign does to Google's picture of your site

Google keeps a record of your pages: each address (URL), what the page is about, and how much other sites and your own links vouch for it. Your rankings sit on those addresses.

When a redesign changes an address, say `/roof-repair` becomes `/roofing/repair`, the old one stops working. Google finds a dead end where a ranking page used to be, and the new page starts with no history.

A redirect fixes that. A 301 or 308 redirect is a permanent forwarding note on the old address: this page moved, here is where it lives now. Google follows it and, over time, treats the new page as the one to rank.

So the job is easy to describe. Every old address that mattered needs a forwarding note to the one new page that replaces it.

## The spreadsheet nobody wants to make

That forwarding list is a redirect map. It has two columns, old URL and new URL, and it is dull to build. That is exactly why it gets skipped.

![Redirect map: one-to-one redirects versus sending every old page to the homepage](/assets/images/blog/redirect-map.svg)

Build it from your current site, before anything changes. Start with:

- every URL in your sitemap
- the pages that bring the most visits (your analytics will tell you)
- the pages other websites link to (Search Console's Links report lists them)

Then give each one a single matching new home. The roof repair page goes to the new roof repair page. A blog post goes to the same post at its new address. Images and other files that people find through search count too.

## The homepage shortcut

The tempting move is to send every page you didn't map to the homepage. It feels tidy. Google reads it differently.

When an old page about roof repair lands on a homepage about everything, Google may treat it as a soft 404: a page that claims to exist but doesn't deliver what the old one did. The ranking doesn't move across. It just expires.

If a page really has no replacement, let it return a 404 (not found) or 410 (gone). That is honest, and Google handles it fine. Keep redirects for pages with a real successor.

## Change one thing at a time

Redesigns rarely change only the design. The same launch often renames pages, merges services, moves platforms and sometimes switches domains.

![Changing domain, platform, URLs and design in one launch versus one at a time](/assets/images/blog/one-change.svg)

Each of those can shake your rankings on its own. Stack them and, when traffic drops, you have four suspects and no way to question them. Google's own site-move advice is to change one thing at a time, for example moving the domain first and changing the layout later.

If the business needs it all in one go, then the redirect map has to cover all of it.

## What a normal dip looks like

Even a careful migration wobbles. Google has to recrawl the old addresses, follow the redirects and settle on the new pages. Google says that takes a few weeks or more for a medium-sized site, and longer for a large one.

![Search traffic after a redesign: a mapped site dips and recovers, an unmapped one drops and stays down](/assets/images/blog/chart-dip.svg)

A dip that climbs back is the cost of moving house. A drop that stays flat for a month is a sign of missing redirects, and waiting won't fix it.

## Your launch checklist

**Before launch**

- Build the redirect map from your sitemap, your top pages and your linked pages.
- Set up server-side 301 or 308 redirects, one old URL to one new URL.
- Point old URLs straight at their final address. Google suggests no more than three hops in a chain.
- Remove any `noindex` tag left over from the staging site.
- Give each new page a canonical tag that points to itself.
- Update internal links so your own menus and posts use the new addresses.

**Launch day**

- Open a sample of old URLs and check each lands on the right page.
- Submit the new sitemap in Search Console.
- If the domain changed, use Search Console's Change of Address tool. It is for domain moves only, not for changes inside one site.

**The months after**

- Watch Search Console's Pages report for a spike in "Not found".
- Compare search queries for your best pages before and after launch.
- Keep the redirects for at least a year. Longer costs you nothing.

## Sources

- Google Search Central: [Site moves with URL changes](https://developers.google.com/search/docs/crawling-indexing/site-move-with-url-changes)
- Google Search Central: [Redirects and Google Search](https://developers.google.com/search/docs/crawling-indexing/301-redirects)
- Search Console Help: [Change of Address tool](https://support.google.com/webmasters/answer/9370220)
