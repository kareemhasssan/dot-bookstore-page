# Dot Bookstore: Website Overhaul Proposal

Author: abdelkareem hassan · Group <n1> · 1 January 2027

## 1. Today’s site

A single page on GitHub Pages with a welcome header, an empty main area and a footer. Three problems from the audit:

- The page has no meta description.
- The page renders as plain, unstyled text.
- There is no catalogue, search or way to ask to be notified.

## 2. Lighthouse audit (Mobile)

| Category | Score | Top finding | Fix |
|---|---|---|---|
| Performance | 100 | No major issue in the score | Keep images small as content is added |
| Accessibility | 100 | No automated failures in the score | Keep good contrast, add alt text to covers |
| Best Practices | 96 | Browser errors were logged to the console (404)  | Add the missing style.css |
| SEO | 90 | Missing meta description in `index.html` | Add `<meta name="description">` |

![Lighthouse scores](images/lighthouse-before.jpg)

## 3. Goals

- Performance 90+ on Mobile, with Largest Contentful Paint under 2.5 s.
- Accessibility 95+ and SEO 100 on every page.
- A customer can find a book by title in under 30 seconds.

## 4. Proposed site

| Page / feature | Type | Why |
|---|---|---|
| About | Static | Content rarely changes |
| Catalogue with search | Full-stack | The book list changes and must be searchable |
| Notify me form | Full-stack | Requests must be validated and saved |

## 5. Tools

HTML, CSS and JavaScript for the front end, hosted on GitHub Pages. Node.js and Express for the API, hosted on a server platform. MongoDB for books and notification requests.

## 6. Plan

1. **Phase 1:** responsive static pages (Home, About), styling and meta descriptions.
2. **Phase 2:** database, API and searchable catalogue.
3. **Phase 3:** the Notify me form, saving requests through the API.

## 7. How we work

Each task gets its own branch from an up-to-date `main`. Every change goes through a pull request, and one teammate reviews it. The author fixes the comments, and the reviewer approves and merges. Nobody pushes directly to `main`.

## 8. Risks

- **The book list gets out of date again:** give the owner a simple protected admin page to update it.
- **Customer emails are exposed:** use HTTPS, validate input and keep database secrets out of the repo.

## Part A answers

**1. Static or full-stack?** A static site serves ready-made files, while a full-stack app has a front end, an API and a database. The About page can be static because it rarely changes. The catalogue needs full-stack so the list can be updated and searched. The Notify me form also needs it, because GitHub Pages cannot process or store requests by itself.

**2. Three most important problems on the old site.** The 2.4 MB hero photo gives a 7.8 s Largest Contentful Paint and hurts phone users, so I would resize and compress it. Loading over `http://` puts visitors’ data at risk, so I would serve the site over HTTPS and redirect old links. Light grey text and covers without alt text hurt people with low vision and screen reader users, so I would raise the contrast and write alt text.

**3. Build order.** First come fast, accessible static pages, because they fix today’s problems at low cost. Second comes the catalogue with its API and database, which is the main thing customers need. Third is the Notify me form, which depends on the book data. Developers work on separate branches and merge through reviewed pull requests, so nobody overwrites another person’s work.
