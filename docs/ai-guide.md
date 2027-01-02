# Using AI with AD-EDIT5

## First, draft an announcement in chat

On your phone or PC, ask an AI to write a short announcement for **Hanabiyori**, a fictional flower shop. The reply stays in the chat. You don’t need to sign in to AD-EDIT5, and nothing on the website changes.

> Write a headline and a short announcement for Hanabiyori's website. Starting December 1, the shop will open at 10 a.m. Do not invent a closing time.

Ask for a version half as long. Does it still say **December 1** and **10 a.m.**? The writing can change, but the facts must not.

## Next, enter the announcement in AD-EDIT5

For this step, use an AI agent on your PC. Sign in to your staging site and let the agent enter the approved headline and text in the AD-EDIT5 editor. Ask it to stop before saving so you can review the article.

**Which files should my agent read?** The **Japanese originals in the AD-EDIT5 release package for your installed version** are authoritative. Point your agent to those files; do not replace them with English translations. For your own reference, use the [v5.2 specification index](../reference-translations/v5.2/README.md) and the [English translation of the operating policy](../reference-translations/v5.2/en/ProjectMainGuide.md).

**Prefer a visual walkthrough?** Start with [Chapter 4: AI Basics: Trying Out Codex](https://adedit.net/ademiweb/?lang=en#page=77), then see how Ademi uses it with the CMS in [Chapter 5: Getting Started with AD-EDIT × AI](https://adedit.net/ademiweb/?lang=en#page=113).

## Contents

1. [Choose an agent that can do the job](#1-choose-an-agent-that-can-do-the-job)
2. [Decide what the agent may do](#2-decide-what-the-agent-may-do)
3. [Connect the project folder](#3-connect-the-project-folder)
4. [Update an article through the browser](#4-update-an-article-through-the-browser)
5. [Edit a skin on your PC](#5-edit-a-skin-on-your-pc)
6. [Use the API for a repeatable update](#6-use-the-api-for-a-repeatable-update)

## 1. Choose an agent that can do the job

For skin work, the agent needs access to an approved **local folder**. For updates in the control panel, it needs access to the **signed-in browser**. A PC-based agent such as Codex or Claude Code may suit the job; check the tools and permissions available in your session. A product name, a screenshot or a URL is not proof of access.

> Without changing anything, list the top-level names in the project folder I selected. In the staging control panel I opened, tell me which content section is selected and name two visible controls. If you cannot see either location, say which one.

## 2. Decide what the agent may do

Give the agent a site, a target and a stopping point. A CMS save can publish immediately. Approval to draft an article is not approval to save it, upload a photograph, send mail or delete the previous article. The public demo is for viewing; use your own staging installation to practise changes.

> Work only on Hanabiyori's staging site. Use fictional copy and a photo I have cleared for publication. I will sign in myself. Show the proposed changes and stop before saving or uploading anything.

Keep passwords, customer lists and API tokens out of prompts and logs. If a submission times out, check the saved state before retrying: a missing confirmation is not proof that nothing happened.

## 3. Connect the project folder

1. Create a project folder on your PC. Keep a local working copy of the site's files, for example in `site/`.
2. Copy the Japanese `docs/` directory from your AD-EDIT5 release package into the project folder, retaining filenames and content. Register the **project folder**, not your entire drive, with the agent.
3. In a project chat, give the site name, purpose, intended pages, staging URL and local root. Ask the agent to read the policy before proposing project rules. Reuse existing guides and logs rather than overwriting them.
4. Next point the agent to the **product specifications for the first task**. A folder being available does not mean the agent has read it. Ask it to name the files it used before giving it permission to change anything.

> We are building Hanabiyori with AD-EDIT5. The pages are Home, News, Seasonal flowers and Contact. The working copy is in site/. Read the package originals docs/ProjectMainGuide.md and docs/public-ai-operation.md. Propose a short PROJECT_GUIDE.md and a WORKLOG_CURRENT.md entry, or identify the existing ones. Do not create files yet.

The package policy explains **how to work**; your `PROJECT_GUIDE.md` identifies **this site and its rules**. Task guides cover details, such as who approves a photo. The work log records **what happened and what remains**. None of these replaces the specification for the editor you are about to use.

## 4. Update an article through the browser

Sign in to staging yourself. Open the intended content section and choose **Edit** to work on records, not **Config** to change how the section works. Confirm the section and article number before typing. In examples, `/info/` means the shop's news section; use your site's actual path.

> Read docs/public-browser-admin.md and docs/public-editor-gui.md from the package. In the staging News section (Page editor), enter the approved opening-hours headline and body as a new article. Do not overwrite an existing number. Show me the number, both fields and the publication setting. Stop before saving.

After approval for that record, save once. Reopen it and check the stored date and time in the text. Then check the **visitor-facing page** separately. When the article includes a picture, uploading the file only puts it in the section's library: place the cursor in the body, select the file and insert its tag where the picture should appear.

| For this job | Point the agent to this part of the control panel |
| --- | --- |
| Add a content section or change its editor | **Content settings**. Confirm directory, editor type and effect on existing content first. |
| Change links shared across pages | **Menu settings**. Identify the menu zone; preview both the home page and an inner page. |
| Update an announcement or a static page | Page editor (`pgedit`) for article blocks; HTML editor (`htedit`) for an individual HTML page. |
| Maintain a structured catalogue | Custom editor (`tmpedit`). Change one record; changing fields or templates affects other records too. |
| Design an enquiry form | Form editor (`mail`). Review its DSL and entry, confirmation and result screens. A live submission or an email needs separate approval. |
| Change the shared layout in the browser | **Skin editor**. Confirm the exact filename and preview the affected page types before applying changes site-wide. |

## 5. Edit a skin on your PC

Work on a copy of **PlaneSkin**. Check the home page (`index.shtml`) and the inner-page template (`skin/skin.html`) together. The home page includes fragments using SSI; inner pages use skin placeholders. A change visible on one page is not necessarily visible on the other. Check `skin/view.html` too if the site uses a separate detail template.

> Read docs/public-skin-guide.md and docs/public-desktop-ftp.md. In the PlaneSkin working copy, propose a header with the shop name and a News link. Identify which menu fragments, templates and CSS would change. Keep the existing SSI directives and menu/body placeholders intact. Show a local preview; do not upload.

Compare desktop and narrow layouts, including the article detail and the form if they share the header. Approve the exact files and destination separately before deployment.

## 6. Use the API for a repeatable update

Use the browser for an occasional edit. Consider the API when you need to repeat a well-defined update, such as importing a seasonal catalogue. The API is a **separate package**, not an automatic part of a CMS installation. Check the installed CMS and API versions, configured endpoint, permitted target and supported actions. Do not guess an endpoint or paste a token into chat.

> Read the CMS package's docs/public-api-reference.md and docs/public-api-operation.md, then the installed API package's README.md and matching ae5apisys_docs/. Using staging only, identify the seasonal catalogue target and retrieve one record. Show a proposed before-and-after change for the price field and the recovery procedure. Do not apply it.

Resolve the target, read and validate where supported, inspect the difference, and prepare a backup. After separate approval, apply once; read the record back and check the public result. If the API is unavailable, report that limit rather than silently switching to production or to direct file writes.

[Japanese guide and illustrated examples](https://adedit.net/ai-guide/) · [Japanese technical documentation](https://adedit.net/docs/)
