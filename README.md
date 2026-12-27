# AD-EDIT5

**English** · [日本語](./README-ja.md)

AD-EDIT5 is a lightweight, open-source hybrid CMS built with Perl CGI. Keep your existing HTML and CSS. Let editors update just the sections you choose, and publish the same content as web pages and JSON. AD-EDIT5 stores content in files and requires no database.

[Try the demo](https://adedit.net/demo/) · [Download](https://github.com/NorenzPRO/AD-EDIT5/releases/latest) · [Latest news](https://adedit.net/info/) · [Official website](https://adedit.net/)

> Access to the official website is partially restricted from outside Japan. Some pages may be unavailable.
>
> The official website, [development blog on Qiita](https://qiita.com/NorenzPRO), and [@adedit on X](https://x.com/adedit) are primarily in Japanese. To read them in your language, open a page in your browser and choose **Translate** from the browser menu.

## Try the v5.2 admin interface

Choose **English, Japanese, Simplified Chinese, Traditional Chinese, or Korean** at sign-in. After signing in, you can switch between light and dark modes at any time. Changing the interface language leaves the site's content in its original language.

1. Open the [Hanabiyori demo login](https://hanabiyori.adedit.net/cmsPanel/). Choose **English** under **Language** and click **見学用にログイン** (Enter demo).
2. Open [the flower shop website](https://hanabiyori.adedit.net/) in another tab and select **旬花** (Seasonal Flowers).
3. Find the same section in the admin interface. Compare the fields for a flower’s photo and description with the published page.

The demo lets you explore the editing screens. Saving, deleting, uploading files, and sending email are disabled. Please use sample data only.

## How hybrid publishing works

You can start by making just the news section of an existing site editable. For projects that also need a data feed, AD-EDIT5 lets you design two views of the same entry.

| View | Example for a flower shop |
| --- | --- |
| Primary view | Render the flower’s name, photo, and care instructions on a web page using your HTML template. |
| Secondary view | Send the name and photo URL as JSON to an in-store display. |

The florist updates the entry once. You decide which fields each view includes and how to format them.

## Five built-in editors

| Editor | What you can do |
| --- | --- |
| Page (`pgedit`) | Arrange content blocks on a page or publish a news list with individual articles. |
| HTML (`htedit`) | Manage multiple pages in one folder and switch between visual and HTML editing. |
| Custom (`tmpedit`) | Define fields and templates for a product catalog, portfolio, or FAQ. |
| Form (`mail`) | Build contact and registration forms. Connect a form to an event listing so visitors can sign up. |
| Newsletter (`mag`) | Draft newsletters, manage mailing and suppression lists, and check recipients before sending. |

In v5.2, the custom editor lets you select a range of article numbers for each view. For example, you can show the full catalog on the website and send only a selected range to a display.

[Explore the editors with screenshots](https://adedit.net/functions/)

## Install or update

**New installation**

1. Check that your host supports Perl 5.8 or later, CGI execution, configurable file permissions, and Server Side Includes (SSI). Email delivery uses `sendmail`. Image resizing uses ImageMagick’s `convert`.
2. Open the [latest GitHub release](https://github.com/NorenzPRO/AD-EDIT5/releases/latest). Under **Assets**, download the file ending in `.pack.zip` (for example, `adedit5.2.0.pack.zip`). GitHub’s automatic **Source code** archives contain only the repository files. The installer is in the release package.
3. Unzip the package locally. Follow the [illustrated setup guide (Japanese)](https://adedit.net/setup/) to upload `setup.cgi` and `adedit5.tar`, set permissions, and run the installer.
4. After installation, remove both setup files from the server. Change the initial admin password and save the system settings once before you start editing.

**Existing v5 site**

Back up the site first. Use the updater on the [official download page (Japanese)](https://adedit.net/download/).

## Develop with AI assistance

Each release includes matching Markdown specifications in `docs/`. Give the relevant files to a coding assistant such as ChatGPT/Codex or Claude Code. For example, try this with a copy of your site:

> Read the bundled specifications and inspect my homepage. Show me how to make only the news section editable while keeping the current HTML classes and CSS. List the files you would change before editing anything.

AD-EDIT5 has no built-in generative AI. You choose the tool and review and test its changes before deployment.

[Latest specifications](https://adedit.net/docs/) · [Documentation guide](./docs/README.md) · [AI workflow guide](https://adedit.net/ai-guide/)

## News and development

- [Official announcements](https://adedit.net/info/) — releases, security updates, and project news.
- [NorenzPRO on Qiita](https://qiita.com/NorenzPRO) — tutorials, development stories, and examples of building sites with AI.
- [@adedit on X](https://x.com/adedit) — short updates and links to new articles.

## Repository and license

NorenzPRO uses this repository to publish documentation and release announcements. We do not handle support requests or bug reports through GitHub.

AD-EDIT5 is released under the [MIT License](./LICENSE). Bundled third-party components retain their respective licenses.

Developed by **NorenzPRO Ltd.** in Okinawa, Japan.
