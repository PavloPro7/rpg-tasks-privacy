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
| `tools/skill-rust/index.html` | `/tools/skill-rust/` | Skill rust calculator (free tool) |
| `answers/index.html` | `/answers/` | "Which app should I use?": direct answers, built from `_data/answers.yml` |
| `compare/index.html` | `/compare/` | Comparison table with other apps; lists every post tagged `Compare` |
| `use-cases/index.html`, `use-cases/*.md` | `/use-cases/`, `/use-cases/<name>/` | One page per use case |
| `numbers/index.md` | `/numbers/` | XP, level table, rust and league rules |
| `legal-notice.html` | `/legal-notice.html` | Legal notice, English |
| `impressum.html` | `/impressum.html` | Impressum, German (§ 5 DDG) |
| `de/index.html` | `/de/` | German start page |
| `de/blog/rpg-tasks-vs-habitica.md` | `/de/blog/rpg-tasks-vs-habitica/` | German version of the Habitica comparison |
| `de/tools/skill-rust/index.html` | `/de/tools/skill-rust/` | German skill rust calculator |
| `404.html` | | "Page not found" |
| `feed.xml`, `sitemap.xml`, `robots.txt` | | Generated for feed readers and search engines |
| `llms.txt`, `llms-full.txt` | `/llms.txt`, `/llms-full.txt` | A plain-text map and summary of the site for AI assistants; they list new posts and FAQ entries by themselves |

Shared parts:

- `_layouts/default.html`: the page shell (head, navigation, footer)
- `_layouts/post.html`: the blog post page
- `_layouts/guide.html`: use-case pages and the numbers page (Markdown with a
  short answer on top)
- `_includes/`: navigation, footer, store buttons, post card
- `assets/styles.css`: all styling, in the app's dark purple brand
- `assets/img/`: icon, phone images, store screenshots, avatars, link preview
- `assets/fonts/`: Outfit and Inter (SIL Open Font License, see the `OFL-*.txt` files)
- `_data/faq.yml`: the questions and answers (one place for the FAQ page, its
  structured data and `llms-full.txt`)
- `_data/answers.yml`: the questions on `/answers/` (also printed in
  `llms-full.txt`)
- `_data/i18n.yml`: navigation, footer and post texts in English and German
- `_data/rust.yml`, `_includes/rust-calculator.html`: texts and code of the
  skill rust calculator
- `_data/chooser.yml`, `_includes/chooser.html`: the "RPG Tasks or Habitica"
  chooser used in the comparison post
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

## Answers, comparisons, use cases and numbers

These pages exist so that search engines and AI assistants find a direct,
checkable answer. Rules for all of them: the answer comes first, say when
another app is the better choice, and never print a number that is not in the
app's code or on the other app's own site.

- **A new answer:** add an entry to `_data/answers.yml` (question as people
  type it, answer in the first sentence) and change `updated:` in
  `answers/index.html`.
- **A new comparison:** write a post in `_posts/` with `tag: Compare`. It
  appears on `/compare/` by itself. Add the app as a row in the table in
  `compare/index.html`.
- **A new use case:** copy one of the files in `use-cases/`, keep
  `layout: guide` and set `permalink: /use-cases/<name>/`. The first paragraph
  is the short answer and ends with `{: .answer}` on its own line. Add a card
  for it in `use-cases/index.html` and a line in `llms.txt`.
- **The numbers:** `/numbers/` and the use-case pages repeat values from the
  app's code (`lib/models/skill.dart`, `skill_rust.dart`,
  `lib/utils/league_config.dart`, quest XP in `lib/providers/app_state.dart`).
  When one of them changes in the app, search the site for the old value and
  update `numbers/index.md`, the use-case pages, `_data/answers.yml` and
  `llms-full.txt`, then change "model_version" in their top blocks.

## German pages

A page is German when its top block says `lang: de`. Navigation, footer and
dates then switch to German (texts in `_data/i18n.yml`).

Pages that exist in both languages name each other, and that is what creates
the `hreflang` tags and makes the EN / DE switch in the navigation jump to the
same page in the other language:

```yaml
translations:
  en: /tools/skill-rust/
  de: /de/tools/skill-rust/
```

Put the same block in both files. A page without it gets no `hreflang`, and
the switch leads to the other language's start page.

The German sentence that says what the app is lives in `_config.yml` as
`one_liner_de`. Keep it identical on every German page and profile.

German store screenshots are in `assets/img/shots/de/`.

## Impressum

`impressum.html` (German) and `legal-notice.html` (English) print the name,
address and email from `_config.yml`. To add a phone number or a VAT ID, fill
in `impressum: phone:` and `impressum: vat_id:` there; an empty value prints
no line. Both pages are linked in the footer of every page.

## Skill rust calculator

`/tools/skill-rust/` uses the same numbers as `lib/models/skill_rust.dart` in
the app. If the model changes in the app, update three places: `PROFILES` in
`_includes/rust-calculator.html`, the two tables in each calculator page
(English and German), and the formula line in `llms-full.txt`. Also change the
"Model as in app version" note at the bottom of both pages.

## Store links and tracking

Every store button and store link on the site uses `app_store_link` and
`play_store_link` from `_config.yml`:

- App Store: `?ct=website`. Apple only shows a campaign in App Analytics when
  the link also has your provider ID, so add `&pt=YOUR_ID` there.
- Google Play: `&utm_source=rpgtasks.com`, visible in Play Console under
  Store analysis.

`app_store_url` and `play_store_url` stay clean; they are used in `llms.txt`
and in structured data.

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
- Update the Free and Premium lists in `index.html` and `de/index.html`, the answers in
  `_data/faq.yml` and the plain-text summary in `llms-full.txt` when limits,
  XP rules or plans change.
- Re-check competitor facts in comparison posts, `compare/index.html` and
  `_data/answers.yml` every few months.
- Keep the support mailbox in `_config.yml` active.
