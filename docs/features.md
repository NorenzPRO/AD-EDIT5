# AD-EDIT5 features and workflows

[AD-EDIT5](../README.md) · **English** · [日本語](./features-ja.md) · [Technical documentation](./README.md)

[Admin interface](#admin-interface) · [Hybrid publishing](#hybrid-publishing) · [Editors](#five-editors) · [Site settings](#five-site-management-tools) · [Access](#access-control) · [Backups and migration](#backups-and-migration) · [AI assistance](#ai-assistance)

## Admin interface

Choose a section in the left menu. Use **Edit** for day-to-day updates and **Settings** to change how that section works. The site administrator can assign those permissions separately. The dashboard below is shown in English in dark mode. The other screenshots from the [official feature guide](https://adedit.net/functions/) show the Japanese interface.

![English admin dashboard in dark mode, with the section menu on the left and the setup guide on the right](./admin-dashboard-en-dark.png)

At sign-in, choose English, Japanese, Simplified Chinese, Traditional Chinese, or Korean under **Language**. This changes the controls. Your articles, field names and site navigation keep the wording you entered.

![Language selector on the sign-in screen](https://github.com/user-attachments/assets/1119d400-2290-4cdc-810c-77ced8c2ad05)

Once signed in, use the switch beside **SiteCheck** to change between light and dark modes.

![Theme switch at the right edge of SiteCheck](https://github.com/user-attachments/assets/b30678a1-c300-420b-b7db-85104adf4310)

### Try the flower shop demo

1. Open the [Hanabiyori admin login](https://hanabiyori.adedit.net/cmsPanel/), choose **English** and select **Sign in as a visitor**.
2. Open the [public site](https://hanabiyori.adedit.net/) in a second tab and choose **旬花** (Seasonal Flowers).
3. Find the same flower in the admin interface. Compare its photo, short introduction and care instructions with the list and detail pages.

Use sample data only. The demo disables saving, deleting, file uploads and email delivery. Some pages may be unavailable outside Japan.

## Hybrid publishing

Start with the HTML and CSS you already have. A **skin** is the HTML template around your content. It can include navigation in `MenuZone` and the selected section in `MainZone`. On an existing page with Server Side Includes (SSI), you can also insert just the latest headlines and keep the rest of the page as it is.

A section can have two output templates. For example, suppose a florist adds one new arrival.

| Output | What the template produces | Where to check |
| --- | --- | --- |
| Primary view | A web page with a photo, name, description and care instructions | PageCheck 1 |
| Secondary view | A JSON feed with just the name and image URL for a shop display | PageCheck 2, when configured |

The second view is optional. It can also produce another HTML layout, CSV, XML or Markdown. You design the fields and format for the receiving system. A display or app needs its own logic to read and present the output.

## Five editors

Choose an editor for each content folder. Expand any example to see its editing screen.

### Page editor (`pgedit`)

Build a page from article blocks or publish a list with detail pages. For a live broadcast, keep the program details visible and schedule the voting notice to appear only while voting is open.

<details>
<summary>Page editor</summary>

![Article blocks in the page editor](https://github.com/user-attachments/assets/cca10a61-260d-4c90-a025-12d7f0a9e6c0)

</details>

### HTML editor (`htedit`)

Keep several standalone pages in one folder. Switch between visual editing and HTML when a page needs custom markup. This works well for an About page and a set of policy pages.

<details>
<summary>HTML editor</summary>

![HTML editor for individual pages](https://github.com/user-attachments/assets/db783352-58cd-445a-9da7-7dc704c4ec2b)

</details>

### Custom editor (`tmpedit`)

Define a repeatable record with up to **40 text fields and 20 attachment fields**. A maker might use model number, product name, photo and a PDF manual. In v5.2 you can select a different range of article numbers for each view, such as the full catalog for the website and a smaller range for a display.

<details>
<summary>Custom editor</summary>

![Custom editor with fields defined for the site](https://github.com/user-attachments/assets/4e736b56-1a19-45fb-a9d4-9832ed6bda39)

</details>

### Form editor (`mail`)

Create a contact or registration form. Link it to an event in `pgedit` or `tmpedit` and pass the chosen session into the form so visitors do not have to select it twice.

<details>
<summary>Form editor</summary>

![Form editor for inquiries and applications](https://github.com/user-attachments/assets/998eafd2-cd33-446e-8d5f-9e74b64aaafa)

</details>

### Newsletter editor (`mag`)

Prepare drafts, maintain mailing and suppression lists, and check the message and recipients before sending.

<details>
<summary>Newsletter editor</summary>

![Newsletter editor and delivery controls](https://github.com/user-attachments/assets/d905f16b-516f-4708-8004-37f7f26609b0)

</details>

## Five site management tools

These settings apply across the site. Expand a section to see what it controls.

<details>
<summary>Content settings</summary>

Register a folder and choose its editor. Duplicate a section before changing its fields or layout.

![Content folders and their assigned editors](https://github.com/user-attachments/assets/2e9b5406-07e3-48fd-9c43-e1386233eea0)

</details>

<details>
<summary>Menu settings</summary>

Group and reorder links by MenuZone, for example in the header, sidebar and footer.

![Navigation links arranged by MenuZone](https://github.com/user-attachments/assets/6c85e59e-499b-4c44-ba69-21a883cc2e31)

</details>

<details>
<summary>Skin editor</summary>

Edit the shared HTML, CSS, JavaScript and images used by the public site.

![Shared design files in the skin editor](https://github.com/user-attachments/assets/d1348b1b-eab9-4301-9049-2f61ea220b50)

</details>

<details>
<summary>System settings</summary>

Manage site-wide options, create a full backup and run the updater.

![System settings for site administration](https://github.com/user-attachments/assets/50405074-d334-48ee-967c-01992a139d7e)

</details>

<details>
<summary>User settings</summary>

Choose which sections each account can edit and which settings it can change.

![User accounts and permissions](https://github.com/user-attachments/assets/fb6f35ca-cdd4-41a3-b299-f7bd4938901a)

</details>

## Access control

For a company news site, give the communications team permission to edit News and check the result. Keep field definitions, templates and system settings with the production team. Test the editor account before handing it over.

During setup you can choose the admin folder name. You can also use separate public and admin hostnames and restrict access to the admin host on your server. Use authentication and appropriate permissions even with a custom folder name.

## Backups and migration

AD-EDIT5 stores content in files, mainly tab-separated text (TSV). No database export is needed. Duplicating one folder is useful before a local change. To restore or move the whole site, take a full backup instead.

1. In **System settings**, create a full `.tar` backup. Download it and keep a separate copy in a private location.
2. Check the [server requirements](../README.md#install-or-update). On an empty destination, use a copy of the backup named `adedit5.tar` alongside the matching `setup.cgi`. Follow the [setup guide](./setup.md).
3. Remove both installation files from the server. Check the hostnames, permissions, sign-in, links, images, both configured views and forms before switching traffic.

For a v5 update, make a backup and follow the instructions for the [official updater](https://adedit.net/download/). Keep the archive until you have verified the updated site.

## AI assistance

Use the Markdown specifications bundled with your release. A coding assistant can help adapt a skin. An agent with browser access can also check the admin interface and compare it with the published page. This workflow needs no dedicated AI API. The CMS does not include a generative AI service.

Try this prompt on a test copy with sample data.

> Read the bundled skin and page editor specifications. Identify the news list in my homepage and propose an SSI integration that preserves its existing CSS classes. Show the proposed changes and wait for approval before saving or publishing.

Review the changes, test a sample entry and check the public output before deployment.

[AI workflow guide](https://adedit.net/ai-guide/) · [Specifications and documentation](./README.md) · [Back to AD-EDIT5](../README.md)
