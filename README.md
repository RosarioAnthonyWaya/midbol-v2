# Midbol Care — Website (Jekyll)

Static site for Midbol Care, built with Jekyll. Converted from a flat HTML/CSS/JS
build to Jekyll specifically to fix the duplication problem in the old version —
header, footer, and nav were previously copy-pasted into all 11 pages, which is
exactly how the earlier drafts kept drifting out of sync with each other.

## Running it locally

```
bundle install
bundle exec jekyll serve
```

Then visit `http://localhost:4000`.

## Structure

- `_config.yml` — site title, description, URL, and the organisation identity
  (`social`, `twitter`, `logo`) that `jekyll-seo-tag` uses to generate meta tags
  and structured data. **`url` is currently a placeholder
  (`https://www.midbolcare.com`)** — update it to the real production domain
  before launch, since canonical URLs, the sitemap, and Open Graph tags are all
  built from it.
- `_layouts/default.html` — the page shell: `<head>`, `{% seo %}` tag, header,
  footer, script tag.
- `_includes/header.html`, `_includes/footer.html` — nav, logo, footer columns,
  newsletter form, social links. Edit these once and it applies everywhere,
  instead of editing 11 files.
- `_data/nav.yml` — the primary nav items. Add a page to the nav by adding a
  line here, not by editing every page's header markup.
- Each page lives in its own folder as `index.html` (e.g. `contact/index.html`,
  `faq/index.html`), with YAML front matter (`title`, `description`) that feeds
  the SEO tags. This mirrors the site's actual URL structure directly in the
  source — no separate `permalink` override needed, since Jekyll's default
  behaviour for `<slug>/index.html` is already `/<slug>/`. The one exception is
  `index.html` at the project root, which is the homepage (`/`).
- `assets/images/logo/` — the full Midbol Care logo set (primary, reversed,
  icon-only, favicons, social-share card).
- `assets/images/photography/` — real photography goes here.

## What's handled

- **SEO**: unique title + meta description per page, canonical URLs, Open
  Graph tags, Twitter card tags, JSON-LD structured data (WebSite + Organization
  publisher), `sitemap.xml`, `robots.txt` — all generated automatically by
  `jekyll-seo-tag` and `jekyll-sitemap` from each page's front matter. One H1
  per page, verified.
- **Conversion journey**: "See the Platform" is the primary call to action
  site-wide, leading to `/platform/`. "Book a Demo" remains available as a
  secondary action. A discreet "Log in" link is in the header (currently a
  placeholder `#` — point it at the real app once self-service login exists).
  No public sign-up anywhere.
- **Product proof**: the homepage dashboard mock-up is labelled "Illustrative
  product interface — names and data shown are fictional." All names in it
  (Alex, John Davies, Mary Morgan, Peter Thomas, "Sunrise Support Services")
  are invented, not real people or organisations.
- **Photography**: one real photo is live on the Who We Support page. It's
  used as scene-setting context, not captioned as "our team" or "our
  customers" — because it isn't; it's stock photography from Pexels, and
  saying otherwise would be exactly the kind of unverifiable claim this whole
  review was meant to catch.
- **Logo**: new Midbol Care mark (rebuilt from the Carium brand PDF, wordmark
  swapped) is live in the header, footer, and favicon.
- **Accessibility (partial)**: every image has real alt text, all internal
  links were checked programmatically against the built site (zero broken
  links), and all 11 pages pass structural HTML validation (`tidy`, zero
  errors). This is not the same as a full WCAG 2.2 AA audit — see below.

## What's still outstanding

- **Security page control status** — the page currently uses careful, honest
  hedging ("designed to align with," "working towards") but doesn't yet
  distinguish active / in-testing / planned per control, because that needs
  real facts about hosting, encryption, backups, and incident management that
  only BYBL can supply.
- **About page** — needs real leadership bios, team photography, and
  verifiable company detail from BYBL. Currently still the shorter, earlier
  version.
- **Real app screenshots** — waiting on BYBL's approval of the developer's
  build, per BYBL's own note.
- **More real photography** — one photo is live; BYBL asked for photography
  showing "skilled professionals, service environments, teamwork" more
  broadly across the site.
- **Full WCAG 2.2 AA pass** — alt text and link integrity are covered; colour
  contrast, keyboard navigation, focus states, and screen-reader testing on
  the mobile menu and forms still need a dedicated accessibility pass.
- **Licensed Suisse Int'l font files** — headers currently use Manrope as a
  close substitute.
- **Real social media URLs and Google Analytics ID** — currently placeholders.
- **Pricing page** — not yet built; needs scope and content from BYBL.
- **`url` in `_config.yml`** — placeholder, needs the real production domain.
