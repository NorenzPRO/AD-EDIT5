# AD-EDIT5 FAQ

English edition of the [official Japanese FAQ](https://adedit.net/faq/). For a first installation, follow the [illustrated setup guide](setup.md). To see the admin screens, open the [feature guide](features.md).

- [About AD-EDIT5](#about-ad-edit5)
- [Downloads, installation and updates](#downloads-installation-and-updates)
- [Admin panel and users](#admin-panel-and-users)
- [Content editors](#content-editors)
- [Skins and site design](#skins-and-site-design)
- [AI and the API](#ai-and-the-api)
- [Backups and server moves](#backups-and-server-moves)
- [Licensing and support](#licensing-and-support)
- [Moving from AD-EDIT v4](#moving-from-ad-edit-v4)

## About AD-EDIT5

### What is AD-EDIT5?

AD-EDIT5 is a lightweight CMS developed in Japan. A designer builds the site with HTML and CSS, and staff use a browser to update news, products and other content. You can manage an entire site or just one section.

### Is it only for flower shops?

No. Hanabiyori is a fictional flower shop used to demonstrate what you can build. [Read Ademi’s manga in English](https://adedit.net/ademiweb/?lang=en).

### Can I try the admin panel before installing?

Yes. Open the [Hanabiyori demo](https://adedit.net/demo/) and compare the public flower listing with its entry in the visitor admin panel. Open **旬花** (seasonal flowers) to see the photo and description fields. The demo allows browsing and disables saving, deletion, file uploads and email delivery.

### Can I add the CMS to just part of an existing HTML site?

Yes. For example, keep the home page and use a Server Side Include (SSI) to display news that staff maintain in AD-EDIT5. Product listings can be managed separately in the same way. See the [skin design guide (Japanese)](https://adedit.net/skins/).

### Do editors need to know HTML or CSS?

Once the designer has prepared the fields and layout, staff can update an article by entering text and choosing photos. Compare the news and seasonal flower editing screens in the [feature guide](features.md).

### Where can I learn how to use it?

Start with the [English feature guide](features.md) for a tour of the editors and administration tools.

For step-by-step help with setup and daily updates, read the [official operations manual (English PDF)](https://adedit.net/docs/file/ae5manual-en.pdf), also available in [Japanese](https://adedit.net/docs/file/ae5manual.pdf). [Read Ademi’s manga in English](https://adedit.net/ademiweb/?lang=en) to see how a designer builds a site from start to finish.

### What does “hybrid CMS” mean here?

AD-EDIT5 can both publish pages and provide content as data for other applications. A product entered once can appear on the website and also be served as JSON to an app. Elsewhere, “hybrid” can also refer to combining static and dynamic page generation.

## Downloads, installation and updates

### What does my web server need?

The server must run Perl 5.8 or later and allow CGI execution in the installation directory. The CGI process needs to read and write files, and you must be able to set permissions. The standard skin uses SSI, email delivery uses `sendmail`, and image resizing uses ImageMagick’s `convert`. Check the [installation prerequisites](setup.md#1-before-you-start) before uploading.

### Do I need a database?

No. AD-EDIT5 stores articles and settings in files on the server.

### Where can I find the latest release, and which file should I download?

The [official download page (Japanese)](https://adedit.net/download/) lists releases, dates and changes. For a new installation from GitHub, open the [latest release](https://github.com/NorenzPRO/AD-EDIT5/releases/latest) and download the `.pack.zip` file under **Assets**. GitHub’s automatic source archives omit the installer. To update an existing v5 site, choose the updater for its installed version.

### How do I install a fresh copy?

Unzip the package locally. Upload `setup.cgi` and the unopened `adedit5.tar` to the same empty directory. Open `setup.cgi` in your browser and use your host’s permission values for directories, executables and log files. Proceed when all three installer checks pass. Once setup finishes, delete both files from the server and keep your local copies. Follow the [illustrated setup guide](setup.md) through the first sign-in.

### Where do I find the setup security key?

On your computer, open the copy of `setup.cgi` you uploaded. Search for `★セキュリティーキー`. On the next line (line 19 in v5.2.0), copy only the characters between the quotes assigned to `$pass`. Paste them into the installer’s **セキュリティーキー** field. [See the screenshots](setup.md#where-do-i-find-the-setup-security-key).

If the installer says **管理画面のログインパスワードを入力してください**, it found existing administrator information and expects the current administrator password. If you intended a fresh installation, stop and check that the URL points to the empty directory you prepared.

### Why does Edit or Config return HTTP 500 just after setup?

Open **System settings**, leave the values unchanged and select **Save system settings** once. This applies executable permissions to the CGI scripts in each content directory. Wait for the page to return, then open **Edit** or **Config** again. If the error persists, check the permissions and ask your host to review the CGI error log. [See the button in the setup guide](setup.md#5-save-system-settings-and-verify).

### How do I update an existing v5 site?

In **System settings**, back up the entire site and download the archive. Get the matching updater from the [official download page (Japanese)](https://adedit.net/download/) and apply it in **System settings**. Then check the admin panel, public pages and any forms in use.

## Admin panel and users

### Can I choose the admin URL?

Yes. Choose the admin folder name during setup. The default is `cmsPanel`. The admin panel cannot rename this folder after installation. The admin panel and public site can also use different hostnames.

### Can I change the administrator’s login details?

Yes. In **User settings**, select the account you want to edit. Change the initial password at first sign-in and verify that you can sign in with the new password. [First sign-in instructions](setup.md#4-sign-in-and-finish-setup)

### Can several people manage one site?

Yes. Create an account for each person in **User settings** and assign permissions for their work. For example, a news editor can update articles while the web team manages site settings.

### Can I edit from a smartphone?

Yes. Open the admin panel in a mobile browser to review articles or correct text. A desktop screen gives you more room when comparing HTML or editing a skin.

### Which languages does the admin panel support?

Choose **Language** on the sign-in page. The five options are Japanese, English, Simplified Chinese, Traditional Chinese and Korean.

### Will choosing English also translate the public site?

No. The language selector changes admin menus and buttons. Content names and article text stay in the language in which they were written.

### How do I switch between light and dark mode?

After signing in, use the switch at the right of **SiteCheck** in the left menu. It changes the admin panel’s appearance. The public site keeps its own colors.

## Content editors

### What can I build with the Page editor?

Arrange blocks with a heading and body to make a single page. For example, enter an introduction, a list of services and directions as separate blocks and reorder them later. For news, you can instead show a list that links to individual articles.

### When should I use the HTML editor?

Use it for standalone files such as a store information page or directions. You can switch between visual editing and editing HTML directly.

### What does the Custom editor do?

Define fields for records such as products, projects or FAQ entries, then design how those fields appear. Each entry supports up to 40 text fields and 20 file attachments. A product record, for example, can have fields for its name, price and photo.

### What can I do with the Form editor?

Build inquiry and registration forms. Connect a form to entries from the Page or Custom editor so visitors can select an event when booking or a product when placing an order.

### What does the Newsletter editor manage?

Draft messages, register recipients, send a test and deliver a mailing to the list. If you run several newsletters, separate confirmation passwords help prevent a mailing from being sent to the wrong list. [Tour of all five editors](features.md)

## Skins and site design

### What is a skin?

A skin is the collection of HTML, CSS and images that determines how a site looks. The skin editor lets you change the logo, colors and placement of content and menus while keeping the articles.

### Can I create my own skin?

Yes. Start with **PlaneSkin**, available in the [skin design guide (Japanese)](https://adedit.net/skins/). Keep the tags that insert content and menus, then adapt the HTML and CSS to your design.

### Can I use Bootstrap and Font Awesome?

Yes. In the standard skin you can use Bootstrap classes for elements such as buttons and Font Awesome icons alongside headings. The [skin design guide (Japanese)](https://adedit.net/skins/) shows the file layout for custom skins.

### Can I edit navigation from the admin panel?

Yes. In the menu settings, choose the menu zone for the header, sidebar or other location. Then edit the labels, destinations and order of its links.

### Where do I edit the home page?

In the standard skin, edit the news section to change articles in the home page’s news list. To change a logo, image or introduction placed directly on the home page, open `/index.shtml` in the skin editor. The shared layout for inner pages is in `/skin/skin.html`.

### Can I redesign a site after launch?

Yes. Make a copy of the skin before editing the logo, colors or layout. Check both the home page and an inner page after making changes.

## AI and the API

### Can I use AD-EDIT5 without AI?

Yes. No AI account or configuration is required. Use the admin panel to write articles, replace photos and change menus.

### Can AI help me write news or pages?

Yes. For a change in opening hours, give the AI the effective date and the new hours. Review the draft before entering it in the editor. The [Hanabiyori writing exercise (Japanese)](https://adedit.net/ai-guide/#guide-first-exercise) walks through an example.

### Do I need the AD-EDIT API to use AI?

No. Drafting text and having a browser-capable assistant enter content in the admin panel both work without installing the API. See the [browser workflow examples (Japanese)](https://adedit.net/ai-guide/#guide-browser).

### When would I use the API?

The separately distributed AD-EDIT API supports site setup, migration, maintenance and repeated work with structured data. Routine article editing can be done entirely in the admin panel. Check supported versions and installation requirements in the [API documentation (Japanese)](https://adedit.net/api/).

## Backups and server moves

### How do I back up a site?

Create a full-site backup in **System settings**, then download the resulting tar archive and keep it locally. To duplicate a single content section, such as a product catalog, use the content settings.

### How do I move a site to a new server?

Rename the full-site backup to `adedit5.tar`, upload it alongside `setup.cgi` to the new server and run setup. After restoration, sign in with an account from the backup. Open **System settings** and select **Save system settings** once with the values unchanged to apply permissions to the restored content directories. Remove both setup files from the server. Before switching traffic, verify URLs, paths, page display and form behavior. [Hanabiyori migration walkthrough (Japanese)](https://qiita.com/NorenzPRO/items/d5c137f05c32d22cd5a7)

## Licensing and support

### Is AD-EDIT5 free?

Yes. The core is free to use under the [MIT License](../LICENSE). Bundled third-party components retain their own licenses.

### May I use it commercially?

Yes. The core license permits commercial use, including company websites and store catalogs. [License terms](../LICENSE)

### Can an agency or freelancer deliver a client site built with AD-EDIT5?

Yes. When copying or redistributing the core, retain its copyright and permission notices. [License terms](../LICENSE)

### Where can I ask for help or report a problem?

Use the [official contact form (Japanese)](https://adedit.net/contactus/). For a bug report, include the AD-EDIT version, the screen you were using and what happened. You can also ask about configuration, site production, customization or ongoing site management.

## Moving from AD-EDIT v4

### Where can I find the v4.x documentation?

The [v4 archive (Japanese)](https://ver4.adedit.net/) holds previous packages and documentation. Support for v4.x has ended. The v4 and v5 storage formats are incompatible.

### How do I migrate a v4 site to v5?

Back up v4 and install v5 separately. Migrate articles, attachments, settings, menus and skins, then rebuild forms for v5. Check page display and form submissions before switching over. A v5 updater cannot perform this migration in place. [v4 migration guide (Japanese)](https://adedit.net/docs/public-v4-migration.md) · [Form migration guide (Japanese)](https://adedit.net/docs/public-mail-migration.md)

### Where do v4 single-level and two-level pages go?

Use the v5 Page editor for both. Choose the single-level layout to display article blocks consecutively on one page, or the two-level layout for a list that opens individual detail pages.

### What replaces the v4 Template editor?

Use the v5 Custom editor. Recreate fields for the original records, such as a product name, price and photo, then set up the list and detail layouts.

### How do I migrate image navigation, link lists, bulletin boards or maps?

Review what each v4 page actually does. The v5 HTML or Custom editor can present image and link lists. For bulletin boards and maps, identify the posting or display features the site needs and choose a migration approach for each.
