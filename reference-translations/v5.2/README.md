# AD-EDIT5 v5.2 specification index

**Baseline:** the 33 Markdown files in `adedit5pack/docs/` in the **v5.2.0 full installation package**, not a snapshot of a development directory. Names below are relative to that package's `docs/`. The **Japanese originals in the release package are authoritative**. Give your AI agent the originals for the installed version, not this index or an English translation in their place. Do not install translations over the package files.

Use this page to pick what to read, not as a request to load all 33 files. To get started, follow [Using AI with AD-EDIT5](../../docs/ai-guide.md). Browse the [Japanese public documentation](https://adedit.net/docs/) or get the package from the [official downloads page](https://adedit.net/download/). The live documentation may have changed since v5.2.0.

## Choose a starting point

| I want to... | Start with these Japanese originals |
| --- | --- |
| Set up an agent for a site | `ProjectMainGuide.md` for how to work; `public-ai-operation.md` for which CMS workflow to use. |
| Enter an announcement without publishing by mistake | `public-browser-admin.md` and `public-editor-gui.md`. |
| Redesign the home page and inner pages | `public-skin-guide.md`; add `public-desktop-ftp.md` for local work and deployment. |
| Automate an update | `public-api-reference.md` and `public-api-operation.md`, then the documentation matching the **separate API package**. |
| Move a v5 site to another server | `public-security-backup-recovery.md` |
| Migrate from v4.3.5 to v5 | `public-v4-migration.md` |

## Operating policy (1)

| Japanese original | English | Use it for |
| --- | --- | --- |
| `ProjectMainGuide.md` | [Reference translation](en/ProjectMainGuide.md) | Project instructions, task guides, work logs, approval, verification and handover. The policy is shared across projects, not a CMS installation manual. |

## User and site-builder guides (15)

The titles and descriptions below are English navigation aids, not translations of the specifications themselves.

| Japanese original | What it answers |
| --- | --- |
| `public-ai-operation.md` | What should an agent read first, and should this task use a browser, a working copy or an API? |
| `public-setup-guide.md` | How do installation, initial configuration and updating an existing site differ? |
| `public-directory-structure.md` | Where do CMS, content and design files belong? |
| `public-config-spec.md` | Which configuration files govern which settings? |
| `public-browser-admin.md` | How do I work through the control panel, rather than editing files directly? |
| `public-editor-gui.md` | How do I use the control panel settings and the five editors? |
| `public-editor-spec.md` | How do the editors differ in their content models and output? |
| `public-skin-guide.md` | How do SSI, shared menus and skin placeholders produce pages? |
| `public-desktop-ftp.md` | How do I edit a local working copy and deploy the intended files? |
| `public-mail-screen-guide.md` | How do I build and review the screens of a web form? |
| `public-api-reference.md` | What does the CMS support when used with the external API? |
| `public-api-operation.md` | How should a client resolve targets, preview a change, apply it and verify the result? |
| `public-security-backup-recovery.md` | What should I back up and how do I plan recovery? |
| `public-v4-migration.md` | How do I plan a migration from v4.3.5 to v5? |
| `public-mail-migration.md` | How do I rebuild an AD-EDIT v4.3.5 mail form in the v5 Form editor? |

## Developer specifications (17)

Use these when an operating guide does not answer an implementation question. A specification describing a file is not authorization to edit it on a live site.

| Japanese original | Subject |
| --- | --- |
| `dev-ai-operation.md` | Entry point to the detailed developer specifications. |
| `dev-common-spec.md` | Conventions shared across the CMS. |
| `dev-core-cgi-spec.md` | Core CGI programs and responsibilities. |
| `dev-core-sysconf-spec.md` | Reading and writing system configuration (`sysconf.dat`). |
| `dev-core-sysdir-spec.md` | Reading and writing the directory registry (`sysdir.dat`). |
| `dev-core-auth-session-spec.md` | Authentication and session handling. |
| `dev-file-browser-spec.md` | File browser behavior. |
| `dev-view-logic-spec.md` | Public output and view selection. |
| `dev-skin-spec.md` | Skin processing and template integration. |
| `dev-pgedit-spec.md` | Page editor: article records and views. |
| `dev-htedit-spec.md` | HTML editor: individual pages. |
| `dev-tmpedit-spec.md` | Custom editor: field definitions, templates and records. |
| `dev-mail-spec.md` | Form editor: form definition and processing. |
| `dev-mag-spec.md` | Newsletter editor: messages and distribution. |
| `dev-api-spec.md` | External API integration from the CMS side; consult the API package for its version-specific contract. |
| `dev-security-recovery-spec.md` | Security and recovery details. |
| `dev-v4-migration-spec.md` | Detailed conversion rules for v4.3.5 to v5. |

**Version matters.** First, check the separate API package’s `README.md` to confirm that it supports your installed CMS version. Then check the version reported by the installed API’s `ping` and use the matching `ae5apisys_docs/` for endpoint configuration, authentication and available actions. If you cannot verify CMS compatibility or the installed API version, do not perform any write operations.
