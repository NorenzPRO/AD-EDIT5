<p align="left">
  <img src="./docs/adedit5-logo.svg" alt="AD-EDIT5" width="450" height="150">
</p>

# AD-EDIT5

**English** · [日本語](./README-ja.md)

AD-EDIT5 is a lightweight, open-source **hybrid CMS** from Okinawa, Japan. It runs on Perl CGI and stores content in flat files, mainly TSV. No database is required.

Originally developed in 2006, AD-EDIT has a 20-year history. AD-EDIT5 is its modern redesign for the AI era.

[Download the release package](https://github.com/NorenzPRO/AD-EDIT5/releases/latest) · [Feature guide and screenshots](./docs/features.md) · [FAQ](./docs/faq.md) · [Try the demo](https://adedit.net/demo/) · [Official website](https://adedit.net/)

> Access to the official website is partially restricted from outside Japan. Some pages may be unavailable. The [feature guide](./docs/features.md) includes screenshots hosted on GitHub.

## Official manual and manga

| Operations manual | Ademi’s manga |
| :---: | :---: |
| [<img src="./docs/covers/manual-en.jpg" width="110" alt="AD-EDIT5 Operations Manual cover">](https://adedit.net/docs/file/ae5manual-en.pdf) | [<img src="./docs/covers/manga-en.jpg" width="110" alt="Ademi’s Web Design Adventures cover">](https://adedit.net/ademiweb/?lang=en) |
| [PDF](https://adedit.net/docs/file/ae5manual-en.pdf) · [PowerPoint](https://adedit.net/docs/file/ae5manual-en.pptx) | [Read Ademi’s manga in English](https://adedit.net/ademiweb/?lang=en) |

## What can you build?

- **Company website** — Keep your HTML and CSS. Make just the news section editable with Server Side Includes (SSI), or manage the entire site.
- **Product catalog** — Publish a web page and a separate feed from one entry. The [two views](./docs/features.md#hybrid-publishing) can use different fields and formats, including HTML, JSON, CSV and XML.
- **Event site** — Schedule a registration notice independently of the rest of the page. Pass the selected session from the event listing to a sign-up form.

## The v5.2 admin interface

Choose English, Japanese, Simplified Chinese, Traditional Chinese or Korean at sign-in. Switch between light and dark modes at any time after signing in. The language setting affects the interface only.

[![AD-EDIT5 admin dashboard shown in Japanese](https://github.com/user-attachments/assets/40cb1654-6fde-4b8d-afc9-fb76bb98d5a9)](./docs/features.md#admin-interface)

[Explore the read-only flower shop demo](./docs/features.md#try-the-flower-shop-demo) · [See all five editors](./docs/features.md#five-editors)

## Editing and administration

| Built-in editor | Use it for |
| --- | --- |
| Page (`pgedit`) | Scheduled content blocks and news articles |
| HTML (`htedit`) | Standalone pages with visual and HTML editing |
| Custom (`tmpedit`) | Structured records such as products, portfolios and FAQs |
| Form (`mail`) | Inquiries and registrations |
| Newsletter (`mag`) | Drafts, mailing lists and delivery |

The [five site management tools](./docs/features.md#five-site-management-tools) cover content folders, menus, skins, system settings and user accounts. You can [let staff edit news](./docs/features.md#access-control) while keeping the site configuration with the web team.

## Install or update

1. Check for Perl 5.8 or later, CGI execution, configurable file permissions and SSI. Email delivery uses `sendmail`. Image resizing uses ImageMagick’s `convert`.
2. Under **Assets** in the [latest release](https://github.com/NorenzPRO/AD-EDIT5/releases/latest), download the **`.pack.zip`** file. The automatic **Source code** archives do not include the installer. GitHub Releases hosts only v5.x.0 installation packages; for the latest patch releases and updaters, visit the [official download page (Japanese)](https://adedit.net/download/).
3. Unzip locally. Follow the [English setup guide](./docs/setup.md) to upload `setup.cgi` and `adedit5.tar`, set permissions and run the installer. [Japanese setup guide](https://adedit.net/setup/)
4. Remove both setup files from the server. Change the initial admin password and save the system settings once before editing.

Already running v5? [Back up the site](./docs/features.md#backups-and-migration) before using the [official updater](https://adedit.net/download/). You can also use a full backup to restore the site or move it to another server.

## Documentation and AI assistance

Start with the [technical documentation](./docs/README.md). Each release package includes matching Markdown specifications in `docs/`. Use them with ChatGPT/Codex or Claude Code to adapt a skin or check the result in a browser. You choose the AI tool and review the changes before publishing.

[Example prompt](./docs/features.md#ai-assistance) · [Latest specifications](https://adedit.net/docs/) · [AI workflow guide](https://adedit.net/ai-guide/)

## News and development

[Official announcements](https://adedit.net/info/) · [NorenzPRO on Qiita](https://qiita.com/NorenzPRO) · [@adedit on X](https://x.com/adedit)

The official site, development blog and social posts are primarily in Japanese. Use your browser’s **Translate** option to read them in your language.

## Project History

This GitHub repository opened in November 2026. AD-EDIT itself dates to May 2006, when NorenzPRO built a web editing tool in Okinawa, Japan. The series turned 20 in 2026.

- **2006–2009:** The first official website opened on August 28, 2006. After about two years of work on individual sites, NorenzPRO [released AD-EDIT2 as open source](https://qiita.com/NorenzPRO/items/19c1893624a62d51bff5) in June 2008. By September 2009 it was available on SourceForge.JP.
- **2010:** On October 4, hosting provider CPI [began offering AD-EDIT2 with an installer](https://www.cpi.ad.jp/archives/pdf/press/press_101004.pdf). On October 5, JVN published an advisory about cross-site scripting in AD-EDIT2 v3.0.8 and earlier. NorenzPRO coordinated with JPCERT/CC and [provided a fix](https://www.jpcert.or.jp/wr/2010/wr103901.html) ([JVN#69191943](https://jvn.jp/en/jp/JVN69191943/index.html); [CVE-2010-2367](https://www.cve.org/CVERecord?id=CVE-2010-2367)).
- **2015–2025:** SourceForge.JP [became OSDN](https://www.atpress.ne.jp/news/59991) in 2015. NorenzPRO released [v4.3.5](https://ver4.adedit.net/download/index.cgi?pg=0030) on April 24, 2017; development then went on hiatus. In 2025, after efforts to find a successor operator, OSDN [announced that its service would close on March 31](https://www.itmedia.co.jp/news/article/2503/17/1250317113/).
- **2026:** NorenzPRO redesigned the CMS as AD-EDIT5. In December, v5.2 introduced five admin languages and dark mode; this repository became an English-language hub for the guides, manual and manga.

The [IIJ mirror](https://ftp.iij.ad.jp/pub/sourceforge.jp/ad-edit2/) lists historical release packages; the [Wayback Machine](https://web.archive.org/web/20071210025441/http://adedit.norenz.net/) preserves the original website as captured in December 2007.

## License and support

The core is available under the [MIT License](./LICENSE), including commercial use and OEM distribution. Bundled third-party components retain their own licenses.

**NorenzPRO Ltd.** publishes releases and documentation here. We do not handle support requests or bug reports through GitHub.

⭐ Whether you enjoyed the CMS or the manga, we'd be happy to receive your star!
