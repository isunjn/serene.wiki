## Start To Use

If you havn’t create a zola site, use this command to create one (Assuming your site’s name is ‘myblog’):

```sh
zola init myblog
```

Enter this directory:

```sh
cd myblog
```

Add serene theme:

```sh
git submodule add https://github.com/isunjn/serene.git themes/serene
```

## Directory Structure

`myblog`'s directory structure currently look like this：

```
├── config.toml
├── content/
├── sass/
├── static/
├── templates/
└── themes/
    └── serene/
```

Now, create two directories under `myblog/content`: `blog`, `projects` and one `_index.md`, under `blog` and `projects` add `_index.md` too.

```
├── config.toml
├── content/
│   ├── blog/
│   │   └── _index.md
│   ├── projects/
│   │   └── _index.md
│   └── _index.md
├── sass/
├── static/
├── templates/
└── themes/
    └── serene/
```

Change `myblog/content/_indedx.md` ‘s content to this:

```
+++
template = 'home.html'

[extra]
lang = 'en'
+++

Words about you
```

`myblog/content/blog/_index.md`:

```
+++
title = "My Blog"
description = "My blog site."
sort_by = "date"
template = "blog.html"
page_template = "post.html"
insert_anchor_links = "none"
generate_feed = true

[extra]
lang = 'en'
show_post_num = 10
+++
```

`myblog/content/projects/_index.md`:

```
+++
title = "My Projects"
description = "My projects page."
template = "projects.html"

[extra]
lang = 'en'
+++

```

## Favicon

Create a directory called `img` under `myblog/static`.  Serene need some favicon images. You can use [favicon.io](https://favicon.io/favicon-converter/) to generate those files, put the decompressed files in `myblog/static/img`. You also need your avatar image file, set it’s path as `avatar`'s value in `config.toml`, webp format is recommended.

```
├── config.toml
├── content/
│   ├── blog/
│   │   └── _index.md
│   ├── projects/
│   │   └── _index.md
│   └── _index.md
├── sass/
├── static/
│   └── img/
│       ├── favicon-16x16.png
│       ├── favicon-32x32.png
│       ├── apple-touch-icon.png
│       └── avatar.webp
├── templates/
└── themes/
    └── serene/
```

## config.toml

Copy `myblog/themes/serene/example-config.toml`‘s content to `myblog/config.toml`.

Refer to the comments and zola’s document for modification.

**Please note that if you aren’t familar with the TOML file format, do not change the position of every line in `config.toml`.  For example, lines below [extra] must below [extra].**

Setting items marked `[Can be overridden by page config]` can be set individually under [extra] in the front matter of the article to override the default settings.

A more detailed explanation is as follows:

### Icons

Serene use [Remixicon](https://remixicon.com) for icons.  Find the icon you want on Remixicon's website and replace its name with the appropriate location in config.toml.

### Outdate Warning

If one of your posts has timeliness, you can set a out-of-date mark on the page after certain days.

By setting `outdate_warn` and `outdate_warn_days` in config.toml to set the expiration and expiration days of all articles, you can also set it to false, and then set these two parameters in the front matter of a specific article, so as to only affect this one article.

`outdate_warn_text_before` and `outdate_warn_text_after` are the specific content of the warning, the content before and after the number of days respectively.

Whether to show an expiration reminder and the number of days to expire can be configured on a separate post page. It is recommended to set `outdate_warn` in config.toml to `false`, and then enable it separately in front matter of time-sensitive articles.

### Comment

Serene currently supports [gitalk](https://github.com/gitalk/gitalk), [disqus](https://disqus.com/), [disqus_js](https://github.com/SukkaW/DisqusJS), choose one and check the corresponding documentation to learn how to use it, set the value of comment in `config.toml`, such as `comment = "gitalk"` , and set the corresponding parameters.

You can set `show_comment = false` under `[extra]` in the front matter of the article to control whether or not to display comments on a single article.

### Web Analytics

Serene currently supports [Google Analytics](https://analytics.google.com/), [Cloudflare Web Analytics](https://www.cloudflare.com/web-analytics/), [umami](https://umami.is/), [Baidu Statistics](https://tongji.baidu.com/), set `analytics` as the corresponding value and set the corresponding parameters.

### RSS Feed

You can set rss feed for your site, Zola's default feed file is located in the root directory of your site, set `generate_feed = true` in `config.toml`, `feed_filename` can be set to `atom.xml` or `rss.xml`  , corresponding to two different rss file standards.

Serene theme is more like a personal website style, articles are in `/blog` directory, you may want rss file in `/blog` directory instead of root directory, this needs to set `generate_feed = false` in `config.toml`, ` feed_filename = "feed.xml"`, `feed_in_blog_section = true` and set `generate_feed = true` in `myblog/content/_index.md`.

Setting `feed_filename = "feed.xml"` differs in that it uses `title` and `description` from `myblog/content/blog/_index.md`.

### Projects Page

Serene has a projects page where you can display information about your projects, products, etc.

If you want to display this page, set `show_projects = true` in `config.toml`, create a new `data.toml` under `myblog/content/projects`, and add project information in it, the format is as follows:

```
[[project]]
name = ""
desc = ""
links = [
	{name = "", url = ""},
	{name = "", url = ""}
]

[[project]]
name = ""
desc = ""
links = [
	{name = "", url = ""},
	{name = "", url = ""}
]
```

## Customize

In addition to the configuration items in `config.toml`, you can also customize the style of Serene.

Copy `myblog/themes/serene/sass/css/var.scss` to `myblog/sass/css/var.scss`, modify the variable value in `myblog/sass/css/var.scss`, such as modifying the theme Color `$primary-color`.

If you want to modify more content, you only need to copy the files in the `templates`, `static`, `sass` directories in the corresponding `themes/serene` to the myblog directory with the same name, and make changes. Be careful not to modify files under serene directly, these modifications may cause conflicts if you update the theme.

## Shortcodes

Zola supports Shortcodes, which can add some extra styles or templates for easy input beyond the standard Markdown format.

In addition to the standard Markdown's `![img](/path/to/img)` , Serene supports figure shortcodes to add some descriptive text to images in the following format:

````md
{{ figure(src="/path/to/img", alt="some alt text", caption="caption content") }}
````

The alt attribute is optional, but recommended, to help enhance accessibility.

This will display on the webpage as `<figure></figure>` in HTML instead of `<img>`, and the content of the caption will be centered below the image.

Adding origin source information to an image is quite common, you can use the `via` attribute directly, which will display a link called via below the image:

````md
{{ figure(src="/path/to/img", alt="some alt text", via="https://example.com") }}
````

Serene also implements Admonitions using Shortcodes, the effect is shown in [this page](https://serene-demo-site.vercel.app/blog/admonitions) of the demo site, in the following format:

````md
{% info(header="Title") %}
some information content
{% end %}
````

The header attribute is optional, and there are currently 14 Admonitons with the same format.

If readers read your articles via RSS, these Admonitons will appear as regular `<blockquote>` .

Since Shortcodes is not a standard Markdown format, if your article needs to be published on other platforms, you may need to manually change the content, or choose not to use Shortcodes.

Zola itself provides some built-in Shortcodes, see its [documentation](https://www.getzola.org/documentation/content/shortcodes/#built-in-shortcodes).

## KaTeX

You can set `math = true` in the front matter to enable [KaTeX](https://katex.org/) support. Wrap any [valid KaTeX syntax](https://katex.org/docs/supported.html) with `$...$` for inline Mathematics and `$$...$$` for block Mathematics.

## Mermaid

Set `mermaid = true` in the front matter to enable [Mermaid](https://github.com/mermaid-js/mermaid) support. Use shortcode to insert a mermaid diagram:

```md
{% mermaid() %}
flowchart LR
A[Hard] -->|Text| B(Round)
B --> C{Decision}
C -->|One| D[Result 1]
C -->|Two| E[Result 2]
{% end %}
```

## Writing process

Create a new article file under `myblog/content/blog`, zola does not have a command to create a default template file, you may need to save the template yourself, the possible templates are as follows:

```md
+++
title = ""
date = 2022-01-01
draft = true

[taxonomies]
categories = ["one"]
tags = ["one", "two", "three"]

[extra]
lang = "en"
toc = true
show_comment = true
math = false
mermaid = false
cc_license = true
outdate_warn = true
outdate_warn_days = 120
+++

new post about somthing...

<!-- more -->

more post content...
```

It is recommended to add a line `<!-- more -->` at a suitable place in the article (for example, after the first paragraph), and the content in front of it will serve as the description of the page, which will help SEO.

Change `draft` to `true` after the article is written.

For a local preview:

```sh
zola serve
```

Build the site:

```sh
zola build
```

## Deploy

For deploying static sites, please refer to zola's [documentation on deployment](https://www.getzola.org/documentation/deployment/overview/).

## Update

Please check CHANGELOG on GitHub for breaking changes before updating the theme.

```sh
git submodule update --remote
```
