<div align="center">

# 🏫 Grav Open MultiCourse Hub 2

### Ready-to-Run Skeleton Package

<p><em>An open, collaborative home for several courses in one site – inside or outside your LMS, with content in portable Markdown files you control.</em></p>

[![Grav Discord Chat](https://img.shields.io/discord/501836936584101899.svg?logo=discord&colorB=728ADA&label=Grav%20Discord%20Chat)](https://chat.getgrav.org) [![Latest Release](https://img.shields.io/github/v/release/hibbitts-design/grav-skeleton-multicourse-hub?style=flat-square&label=Release)](https://github.com/hibbitts-design/grav-skeleton-multicourse-hub/releases/latest) [![License](https://img.shields.io/badge/License-MIT-blue.svg?style=flat-square)](https://github.com/hibbitts-design/grav-skeleton-multicourse-hub/blob/master/LICENSE) [![PHP](https://img.shields.io/badge/PHP-%3E%3D8.3-8892BF?style=flat-square&logo=php&logoColor=white)](https://learn.getgrav.org/17/basics/requirements)

<p>Try the <a href="https://demo.hibbittsdesign.org/grav-open-multi-course-hub/">demo</a></p>

<p>A free, open-source alternative to <a href="https://github.com/hibbitts-design/grav-skeleton-helios-course-hub">Grav Helios Course Hub</a>, built on <a href="https://getgrav.org">Grav CMS</a> and the <a href="https://github.com/hibbitts-design/grav-theme-bootstrap4-open-matter">Bootstrap4 Open Matter</a> theme, with Markdown file-based content, a built-in Admin panel, and no database required. Helios Course Hub, built on the premium Helios theme, adds a more refined design, a table of contents on every page, and automatic single or multi-course setup.</p>

<a href="https://raw.githubusercontent.com/hibbitts-design/grav-skeleton-multicourse-hub/refs/heads/master/screenshots/screenshot.webp"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/hibbitts-design/grav-skeleton-multicourse-hub/refs/heads/master/screenshots/screenshot-dark.webp"><img alt="MultiCourse Hub homepage with course cards for three example courses, each organised a different way" src="https://raw.githubusercontent.com/hibbitts-design/grav-skeleton-multicourse-hub/refs/heads/master/screenshots/screenshot.webp" width="49%"></picture></a> <a href="https://raw.githubusercontent.com/hibbitts-design/grav-skeleton-multicourse-hub/refs/heads/master/screenshots/screenshot-2.webp"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/hibbitts-design/grav-skeleton-multicourse-hub/refs/heads/master/screenshots/screenshot-2-dark.webp"><img alt="Course homepage for CPT363-1 with this week's module, reminders and required reading, and a course sidebar with LMS links" src="https://raw.githubusercontent.com/hibbitts-design/grav-skeleton-multicourse-hub/refs/heads/master/screenshots/screenshot-2.webp" width="49%"></picture></a>

<a href="https://raw.githubusercontent.com/hibbitts-design/grav-skeleton-multicourse-hub/refs/heads/master/screenshots/screenshot-3.webp"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/hibbitts-design/grav-skeleton-multicourse-hub/refs/heads/master/screenshots/screenshot-3-dark.webp"><img alt="Modules page for CPT363-2 with a card for each module, and the course sidebar on the right" src="https://raw.githubusercontent.com/hibbitts-design/grav-skeleton-multicourse-hub/refs/heads/master/screenshots/screenshot-3.webp" width="49%"></picture></a> <a href="https://raw.githubusercontent.com/hibbitts-design/grav-skeleton-multicourse-hub/refs/heads/master/screenshots/screenshot-4.webp"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/hibbitts-design/grav-skeleton-multicourse-hub/refs/heads/master/screenshots/screenshot-4-dark.webp"><img alt="Module 4 page for CPT363-2 with its slides, and a list of all modules on the right with Module 4 highlighted and its sections listed below it" src="https://raw.githubusercontent.com/hibbitts-design/grav-skeleton-multicourse-hub/refs/heads/master/screenshots/screenshot-4.webp" width="49%"></picture></a>

<p>Open MultiCourse Hub – Courses homepage and a course homepage (top), and the Modules page and a module page of CPT363-2 (bottom)</p>

</div>

> [!NOTE]
> **Soon in maintenance mode:** Grav Open Course Hub and Open MultiCourse Hub will soon be in maintenance mode – bug fixes will continue, but no new features are planned. For new course sites on Grav 2, see [Grav Open Course Space](https://github.com/hibbitts-design/grav-skeleton-open-course-space), their successor for one course or many (a preview release); [existing courses move across](https://github.com/hibbitts-design/grav-skeleton-open-course-space#moving-existing-courses). On Grav 1.7, Open MultiCourse Hub remains a free course starter.

A complete, pre-configured package that gives several courses an open and collaborative home in a single site, inside or outside your LMS. Each course has its own pages, header image, sidebar, and footer, and content can also be shared between courses. Content is stored as simple Markdown files you can keep locally, with a built-in Admin panel for browser-based editing and no database required. Runs on nearly any web hosting service.

## What Sets It Apart

- **Several courses, one site** – a homepage of course cards, with each course getting its own navigation, header image, sidebar, footer, NavBar colour, and favicon
- **Share content between courses** – reuse any page or section across courses with the included Page Inject plugin
- **LMS embedding without LTI** – add `/chromeless:true` or `?embedded=true` to any page URL to show only its content, or display the whole site without its menu, sidebar, and footer
- **Modules, a course blog, or weekly units** – each course is organised its own way: a Modules page with a card for each module, a list of modules (with the current page's sections) beside every module page, and Previous and Next buttons, as in Grav Helios Course Hub; a course blog with Popular Tags, Archives and RSS; or weekly units listed newest first – the three example courses show each one
- **Bring courses over from your LMS** – import a whole Canvas, Moodle, Brightspace, or Blackboard course (a Common Cartridge export), organised by modules, with the free [Common Cartridge Converter](https://grav-common-cartridge-converter.hibbittsdesign.org/) (beta) – see [an example conversion into Open Course Space](https://demo.hibbittsdesign.org/variants/grav-open-course-space-common-cartridge-it2dda/)
- **Open authoring built in** – Git Sync keeps the site in step with GitHub or a similar Git service, with "Edit this Page" links to each page's Markdown source
- **A course-ready structure** – a Home page with "What's Happening This Week" reminders, modules or weekly units, plus schedule and syllabus pages in every course, and resources pages where needed
- **Rich embeds** – Google Slides, H5P, PDF, iFrame, Embedly, and link preview cards, plus badges and buttons, all with shortcodes, and GitHub-style alerts (`> [!NOTE]`) for callouts
- **Course content shortcodes** – learning objectives, key takeaways, reflections, definitions, examples, case studies, references, and more, with the same shortcodes as Grav Helios Course Hub
- **Course search** – search the current course from its sidebar (the **/** key jumps to it; an all-courses box can be added to the homepage)
- **Visual styles** – 2026 Modern (with a tinted NavBar), 2026 Refresh or Classic, with optional Dark Mode
- **Portable by design** – your content is plain Markdown files on your server, ready to move to any tool or host if your needs change

## When is Grav Open MultiCourse Hub a Good Candidate?

Grav Open MultiCourse Hub is a good fit when you:

- Want lightweight, open companion sites for several courses, managed in one installation
- Want each course to have its own look – header image, sidebar, footer, NavBar colour, and favicon
- Value Git-based, open authoring of course materials
- Prefer a simple Bootstrap look you can adjust through theme options

Other options might be better when you:

- Want a structured course site with a table of contents on every page and a more refined design – consider [Grav Helios Course Hub](https://github.com/hibbitts-design/grav-skeleton-helios-course-hub), built on the premium Helios theme
- Have only one course – the [Grav Open Course Hub](https://github.com/hibbitts-design/grav-skeleton-course-hub) is a simpler starting point
- Want a guide or open textbook-style resource alongside a blog, rather than course companions – consider [Grav Open Publishing Space](https://github.com/hibbitts-design/grav-skeleton-open-publishing-space)
- Need real LMS features such as enrollment, grading, or student progress tracking

Already running Open MultiCourse Hub? See [moving to Grav Helios Course Hub](https://github.com/hibbitts-design/grav-skeleton-helios-course-hub#from-grav-open-multicourse-hub) for step-by-step migration guidance. Content using the shared shortcodes (including `[topics]` and the course content shortcodes), GitHub-style alerts, and course card fields moves across unchanged. Helios Course Hub has no course blog, so blog posts move across as ordinary pages, without tags, archives or RSS.

## Quick Start

Open MultiCourse Hub is best suited for authors and educators comfortable with web hosting and folder-based content. An online Admin panel is included for browser-based editing – no code editor required.

### Pre-flight Checklist
1. Confirm your web server meets [Grav's requirements](https://learn.getgrav.org/17/basics/requirements) (PHP 8.3 or higher, or PHP 8.0.2 or higher for the Grav 1.7 version)
2. Have your web server login credentials ready (username and password)

### Installation Steps
1. **Download** the [Open MultiCourse Hub Skeleton](https://github.com/hibbitts-design/grav-skeleton-multicourse-hub/releases/latest/download/grav-skeleton-multicourse-hub.zip) package (a Grav 1.7 version is also available on the [release page](https://github.com/hibbitts-design/grav-skeleton-multicourse-hub/releases/latest))
2. **Unzip** the package onto your desktop
3. **Copy** the entire Grav Open MultiCourse Hub folder to your web server
4. **Open your browser** and go to your site's URL
5. **Create your site administrator account** when prompted
6. **You're done!** – press the preview icon in the Admin Panel to view your site

> [!TIP]
> When copying the Grav Open MultiCourse Hub folder to your web server, copy the **entire folder** – it contains hidden files (such as `.htaccess`) that are not selected by default. Omitting these hidden files can cause problems when running Grav.

## Course Setup

Everything below is done in the Admin Panel, or by editing the files in `user/pages` if you prefer. Folder names such as `02.cpt363-basic` start with a number that sets their order.

### Site Name and Home Page

1. Open **Configuration → Site** and set **Site Title** (shown in the NavBar) and **Description**
2. The Home page, with a card for each course, is the homepage (see below); to use another page, change **Home Page** in **Configuration → System**

### Courses Home Page

The Home page (`01.home`) shows its welcome text, then a card for each course, using each course's header image. To change it, open **Pages → MultiCourse Home**:

- **Content** – the welcome text above the cards
- **Subsite List Card Width (in columns)** – how wide each card is
- **Order By** and **Order** – the order of the cards
- **Show Search Box** – a search box that searches all courses at once

### Courses

Each course is a top-level folder (`cpt363-basic`, `cpt363-intermediate`, `cpt363-advanced`) with a `subsite.md` page of its own and its own pages inside it. A course's card and settings are on its **Content** tab:

| Setting | What it does |
|---|---|
| **Subsite Title** | The course's name, such as CPT363-1 |
| **Subsite List Title** and **Subsite List Description** | The card's title (if different) and description |
| **Instructor(s)** | Shown on the card |
| **Course Card Image** | The card's image, in place of the course's header image |
| **Badge Label** and **Badge Color** | A short status on the card, such as "New" |
| **Course List Group** | Shows the card under a heading |
| **Display this Item in Subsite List** | Whether the card appears on the homepage |
| **Subsite Home Page** | The course's home page, such as `home` |
| **Subsite NavBar Background Color** | The course's own NavBar colour |

The example courses each show different features: CPT363-1 is organised by modules, CPT363-2 adds a course blog (`cpt363-intermediate/blog`), and CPT363-3 is organised by weekly units (`cpt363-advanced/weekly-units`).

### Adding a Course

1. Copy an existing course folder, such as `02.cpt363-basic`, and rename it (or use **Pages → Add** with the Subsite page type, or the Course page type, which uses a `course.md` file as in Grav Helios Course Hub)
2. Set its **Subsite Title** and card settings
3. Edit its pages, sidebar, footer and header image

### Give a Course Its Own Address

Want a course to open at its own address, such as `cpt363.example.edu`? Point a second domain or subdomain at this site's folder (your web host's control panel can do this), then create `user/env/<that address>/config/system.yaml` with:

```yaml
home:
  alias: '/my-course/home'
```

The site's main address still opens as before, and both addresses share the same pages. A `site.yaml` beside it can also give that address its own description and share image – see Grav's [Environment Configuration](https://learn.getgrav.org/2/advanced/environment-config).

### Each Course's Pages

Within a course, the Home page, Modules, course blog, reminders and pages work as in the Grav Open Course Hub – see its [Course Home Page](https://github.com/hibbitts-design/grav-skeleton-course-hub#course-home-page), [Modules](https://github.com/hibbitts-design/grav-skeleton-course-hub#modules) and [Course Blog](https://github.com/hibbitts-design/grav-skeleton-course-hub#course-blog) setup. Each course can have its own blog, and its sidebar shows only that blog's tags and archives.

Each course also has its own shared parts, which don't appear in the menu:

- **Sidebar** (`sidebar`), **Footer** (`footer`) and **Header image** (`headerimage`)
- **Favicon** (`favicon`, optional) – the course's own browser tab icon, as in `cpt363-advanced`

When a course leaves one out, the site-wide version is used.

### Sharing Content Between Courses

To include a page from one course in another, add `[plugin:page-inject](/cpt363-basic/resources)` with the page's route. Edits to the original then appear in every course that includes it.

### Theme Options

Under **Themes → My Theme** (see the [Bootstrap4 Open Matter README](https://github.com/hibbitts-design/grav-theme-bootstrap4-open-matter#theme-options) for every option):

- **Visual Style** – Theme Style (2026 Modern, 2026 Refresh or Classic) and Dark Mode (off, on, or following the visitor's system)
- **Header** – Header Image Height (Standard, Slim, Standard on home pages with slim or hidden elsewhere, or Hidden) and the NavBar's look, colour, position and breakpoint
- **Site options** – a chromeless site (no menu, sidebar or footer), menu dropdowns, and a Creative Commons license
- **Custom Menu Items** – extra NavBar links
- **Git Sync Link** – see below

> [!TIP]
> The slim header shows only the middle of the image, so landscapes, textures, or photos with a centred subject work best.

To get the latest My Theme options on a site created before Open MultiCourse Hub 2.5.5, replace everything from `form:` in `user/themes/mytheme/blueprints.yaml` with:

```yaml
extends@:
  type: bootstrap4-open-matter/blueprints
  context: 'themes://'
```

### Embedding in Your LMS

Add one of these to any page's address to show only its content, without the menu, sidebar or footer, ready to embed in a Canvas, Moodle, Brightspace or Blackboard page:

| Add to the address | For example |
|---|---|
| `/chromeless:true` | `https://yoursite.com/cpt363-basic/home/chromeless:true` |
| `?embedded=true` | `https://yoursite.com/cpt363-basic/home?embedded=true` (carried forward as you follow links) |

Each course's `lms-home` page shows just that course's reminders and preparations, ready to embed as your LMS course's home page. For every option, see the theme's [Page URL Parameters](https://github.com/hibbitts-design/grav-theme-bootstrap4-open-matter#page-url-parameters).

### Git Sync and "Edit this Page"

1. Set up Git Sync in the Admin Panel (its own menu item in Grav 2, or **Plugins → Git Sync** in Grav 1.7), with a repository on GitHub, GitLab, Bitbucket or your own server
2. Under **Themes → My Theme → Git Sync Link**, choose where the link appears and whether it views or edits each page's source

To hide the link on one page, add `?edit_link=false` to its address.

### Callouts and Shortcodes

Start a blockquote with `> [!NOTE]`, `> [!TIP]`, `> [!IMPORTANT]`, `> [!WARNING]` or `> [!CAUTION]` for a callout; the `cpt363-intermediate` Home page's announcement shows an example.

For course content, wrap it in one of these shortcodes, such as `[objectives]...[/objectives]` (see Week 1 of `cpt363-advanced`). Each one except `[excerpt]` can have its own heading, such as `[objectives title="By the end of this week"]`:

| Shortcode | Default heading |
|---|---|
| `[objectives]` | Learning Objectives |
| `[key-takeaways]` | Key Takeaways |
| `[reflection]` | Reflection |
| `[definition]` | Definition |
| `[example]` | Example |
| `[case-study]` | Case Study |
| `[project-brief]` | Project Brief |
| `[process-note]` | Process Note |
| `[feedback-requested]` | Feedback Requested |
| `[exercise]` | Interactive Activity |
| `[announcement]` | Announcement (styled as Important, or set `type="note"`, `"tip"`, `"warning"` or `"caution"`) |
| `[references]` | References |
| `[excerpt]` | – (a quoted passage) |

These are the same as in Grav Helios Course Hub, so content moves across unchanged.

For embeds and more:

| Shortcode | What it adds |
|---|---|
| `[googleslides url="..."]` | Google Slides, 16:9 (add `ratio="4:3"` for 4:3) |
| `[pdf url="..."]` | A PDF viewer (add `ratio="portrait"` for letter or A4 pages) |
| `[iframe url="..."]` | Any embeddable page, 16:9 |
| `[h5p url="..."]` | H5P interactive content |
| `[embedly url="..."]` | A link card from Embedly |
| `[linkpreviewcard url="..."]` | A link card made on your own site, without Embedly |
| `[topics]...[/topics]` | An A–Z topics index, from single-letter headings (`## A`, `## B`, …) inside it; see `cpt363-intermediate/topics` |
| `[badge label="..."]`, `[button label="..." url="..."]` | Badges and buttons |
| `[showifembedded]`, `[hideifembedded]` | Content shown only, or never, when the page is embedded |

Add `title="..."` to the Google Slides, PDF, iframe and H5P shortcodes, so screen readers can say what each embed is. For every shortcode, see the [Bootstrap4 Open Matter README](https://github.com/hibbitts-design/grav-theme-bootstrap4-open-matter#what-sets-it-apart).

### Search and News Feeds

The SimpleSearch plugin adds a "Search course..." box to each course's sidebar that searches just that course; the **/** key jumps to it. With the Courses Home Page's **Show Search Box** on, a search box there searches all courses. To keep a page out of the results, add `simplesearch: process: false` to its frontmatter, as each course's `lms-home` page does.

The unpublished `cpt363-advanced/ux-news` page lists the latest articles from the feeds set in **Plugins → Twig Feeds**. To use it, enable the plugin, set your feeds, and publish the page (or copy it into another course).

## Requirements

- PHP >= 8.3 (or >= 8.0.2 for the Grav 1.7 version)
- Grav CMS 2.0 (included in the package), or Grav CMS 1.7 in the Grav 1.7 version

## Support

**Contact and Support**

- Share your feedback in the [Open Course Hub Survey](https://docs.google.com/forms/d/e/1FAIpQLSeI6SuJYPyKrhQmlnRVxJI9plUiemu5yTLtLLjwKc9QboR8VQ/viewform)
- Follow [@hibbittsdesign@mastodon.social](https://mastodon.social/@hibbittsdesign) on Mastodon for updates
- 👩🏻‍💻🧑🏻‍💻 Join the [Grav Discord](https://chat.getgrav.org) and often find me there
- Add a ⭐️ [star on GitHub](https://github.com/hibbitts-design/grav-skeleton-multicourse-hub) to the Open MultiCourse Hub project repository
- For bugs or feature requests, [open an issue](https://github.com/hibbitts-design/grav-skeleton-multicourse-hub/issues) on GitHub

**Professional Services**

By leveraging his extensive UX design expertise and systems-oriented approach, Paul helps teams and individuals utilize open content in education and publication settings. Professional services include user experience and workflow consulting, premium support subscriptions, workshops, and custom development. Interested? Send a note to [paul@hibbittsdesign.org](mailto:paul@hibbittsdesign.org).

## License

MIT – Hibbitts Design
