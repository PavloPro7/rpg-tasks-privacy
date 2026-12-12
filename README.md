# RPG Tasks public site

The public site for the RPG Tasks app: overview, blog, support, privacy policy
and terms. It is published with GitHub Pages from the `main` branch on its own
domain. The app's own source code lives in a separate repository.

Live address: <https://rpgtasks.com/>

The site used to live at `https://pavlopro7.github.io/rpg-tasks-privacy/`.
GitHub redirects that address to the new domain and keeps the path, so
`.../rpg-tasks-privacy/terms.html` arrives at `https://rpgtasks.com/terms.html`.
The old privacy address was the site root, so it now arrives at the home page,
not at the policy: store listings and the app must point to
`https://rpgtasks.com/privacy.html`.

## Pages

| File | Address | What it is |
| --- | --- | --- |
| `index.html` | `/` | Overview / marketing page (the start page) |
| `privacy.html` | `/privacy.html` | Privacy Policy |
| `app.html` | `/app.html` | Redirect to `/`, kept so old links still work |
| `CNAME` | | Tells GitHub Pages the site's domain (`rpgtasks.com`) |
| `blog/index.html` | `/blog/` | Blog |
| `_posts/*.md` | `/blog/<name>/` | Blog posts |
| `faq.html` | `/faq.html` | Questions and answers, built from `_data/faq.yml` |
| `support.html` | `/support.html` | Support |
| `terms.html` | `/terms.html` | Terms of Service (EULA link in the store listings) |
| `delete-account.html` | `/delete-account.html` | How to delete an account |
| `404.html` | | "Page not found" |
| `feed.xml`, `sitemap.xml`, `robots.txt` | | Generated for feed readers and search engines |
| `llms.txt`, `llms-full.txt` | `/llms.txt`, `/llms-full.txt` | A plain-text map and summary of the site for AI assistants; they list new posts and FAQ entries by themselves |

Shared parts:

- `_layouts/default.html`: the page shell (head, navigation, footer)
- `_layouts/post.html`: the blog post page
- `_includes/`: navigation, footer, store buttons, post card
- `assets/styles.css`: all styling, in the app's dark purple brand
- `assets/img/`: icon, phone images, store screenshots, avatars, link preview
- `assets/fonts/`: Outfit and Inter (SIL Open Font License, see the `OFL-*.txt` files)
- `_data/faq.yml`: the questions and answers (one place for the FAQ page, its
  structured data and `llms-full.txt`)
- `_config.yml`: site name, the one-sentence description (`one_liner`),
  addresses, store links, support email, search-engine verification codes

## Write a blog post

1. Create a file in `_posts/` named `YEAR-MONTH-DAY-short-title.md`,
   for example `_posts/2027-01-15-new-flow-stats.md`.
2. Start it with this block, then write the post in Markdown below it:

   ```markdown
   ---
   title: "New Flow stats"
   description: "One or two sentences shown on the blog page and in link previews."
   date: 2027-01-15 10:00:00 +0100
   tag: News
   ---

   The first paragraph of the post.

   ## A heading

   More text, lists, tables and images work as usual.
   ```

3. Commit and push. GitHub Pages rebuilds the site in about a minute and the
   post appears on `/blog/`, on the overview page and in the RSS feed.

Notes:

- The address comes from the file name: `2027-01-15-new-flow-stats.md` becomes
  `/blog/new-flow-stats/`. Do not rename a published post, or its link breaks.
- A post dated in the future is not published until that time.
- `tag` is a free label (`News`, `Guide`, `How it works`, ...). Reuse the same
  spelling so posts group together in "Topics".
- Images: put them in `assets/img/blog/` and write
  `![What the image shows]({{ '/assets/img/blog/file.webp' | relative_url }})`.
- Links to other pages of this site: `[Support]({{ '/support.html' | relative_url }})`.

You can also add a post from the GitHub website or the GitHub mobile app:
open `_posts/`, choose **Add file → Create new file**.

## Hero screenshots and store badges

- **Phone screens.** The two phones on the overview are plain app screenshots
  with a frame drawn by CSS. To update them, save new screenshots over
  `assets/img/screen-skills.webp` (front) and `assets/img/screen-flow.webp`
  (back). Any tall phone screenshot works; about 560 px wide is enough.
- **Store badges.** The App Store and Google Play badges are the official
  artwork, loaded from Apple's and Google's servers (addresses in
  `_config.yml`). Both companies require the badges to be used unchanged: do
  not recolour, crop or restyle them. To host them yourself, download them
  from Apple's App Store Marketing Tools and Google's Play badge generator,
  put the files in `assets/img/` and change the two addresses in `_config.yml`.

## Being found (search engines and AI assistants)

- **One sentence everywhere.** `one_liner` in `_config.yml` is the sentence
  that says what the app is. The site prints it on the overview, in the
  footer, in link previews and in `llms.txt`. Use the same sentence on the
  store listings and on every profile.
- **Questions as headings.** Each entry in `_data/faq.yml` becomes a heading on
  `/faq.html`. Write the question the way people type it and put the direct
  answer, with one concrete fact, in the first sentence.
- **Dates.** Blog posts show their publish date. After changing a post, add
  `last_modified_at: 2027-02-01 10:00:00 +0100` to its top block and the page
  shows "Updated". `index.html` and `faq.html` have `updated:` in their top
  block; change it when you edit them.
- **Search Console and Bing.** Add the property `https://rpgtasks.com/`,
  choose the "HTML tag" method and paste the code into
  `google_site_verification` (or `bing_site_verification`) in `_config.yml`.
  Then submit `https://rpgtasks.com/sitemap.xml` there.
- **robots.txt and llms.txt.** On its own domain the site serves both from the
  root (`https://rpgtasks.com/robots.txt`), where crawlers look for them.
- **Comparison posts.** Start with the question as the first heading, give an
  honest answer in about 100 words, say when the other app wins, and stamp
  competitor facts with the month you checked them.

## Store links

Use these exact addresses in App Store Connect and Google Play Console:

- **Privacy Policy URL:** `https://rpgtasks.com/privacy.html`
- **Terms of Use (EULA):** `https://rpgtasks.com/terms.html`
- **Marketing URL:** `https://rpgtasks.com/`
- **Support URL:** `https://rpgtasks.com/support.html`
- **Account deletion URL (Google Play, Data safety):**
  `https://rpgtasks.com/delete-account.html`

The same privacy and terms addresses belong in the app itself and in the
store description texts.

## Publishing

In the GitHub repository, **Settings → Pages** must be set to **Deploy from a
branch**, branch `main`, folder `/ (root)`. GitHub then builds the site with
Jekyll on every push. Do not add a `.nojekyll` file: the pages rely on that
build.

Domain: the `CNAME` file sets the custom domain to `rpgtasks.com`. At the
domain registrar, point the domain at GitHub Pages (four `A` records for the
apex domain, and a `CNAME` record `www` → `pavlopro7.github.io`; GitHub's
"Managing a custom domain" help page lists the current addresses). When the
DNS check in **Settings → Pages** turns green, tick **Enforce HTTPS**.

If a build fails, GitHub keeps serving the last good version and emails you
the error. The **Actions** tab shows the "pages build and deployment" run.

## Preview on your computer (optional)

With Ruby installed:

```
bundle install
bundle exec jekyll serve
```

Then open <http://localhost:4000/>.

## Keep it true

- Update `privacy.html` and `terms.html` whenever the app starts collecting or
  using data differently, and change the effective date.
- Update the Free and Premium lists in `index.html`, the answers in
  `_data/faq.yml` and the plain-text summary in `llms-full.txt` when limits,
  XP rules or plans change.
- Re-check competitor facts in comparison posts every few months.
- Keep the support mailbox in `_config.yml` active.
