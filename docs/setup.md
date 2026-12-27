# Install AD-EDIT5 on your web server

This guide covers a **new installation of AD-EDIT5 v5.2.x** in an empty directory. It was tested with `adedit5.2.0.pack.zip`. You will finish by opening the editor for the sample News section (`/info/`) without publishing anything.

Updating an existing site and restoring a backup follow separate procedures. Use the matching package’s `docs/public-setup-guide.md` and `docs/public-security-backup-recovery.md` for those tasks.

## 1. Before you start

- Choose an **empty web directory** that you can access over HTTPS and SFTP. You must be able to change permissions. The CGI process must be able to create files and directories there. Restrict access to the installation while you work.
- Confirm that your host supports **Perl 5.8 or later**, CGI execution in this directory and the **tar** command. The v5.2.0 installer uses the Perl modules `CGI` and `CGI::Carp`. The admin tools also use `LWP::Simple`. Ask your host to check these if necessary.
- Enable **Server Side Includes (SSI)** for the standard skin. Email delivery uses **sendmail**. Image resizing uses **ImageMagick** (`convert`).
- Keep the admin panel private from the start. [Step 4](#4-sign-in-and-finish-setup) lists the public defaults and explains how to change the password.

## 2. Download and upload two files

1. Open the [latest release](https://github.com/NorenzPRO/AD-EDIT5/releases/latest). Under **Assets**, download the file ending in **`.pack.zip`**. For the tested version, use [v5.2.0](https://github.com/NorenzPRO/AD-EDIT5/releases/tag/v5.2.0). GitHub’s automatic **Source code** archives do not contain the installer.
2. Extract the ZIP on your computer. Do **not** extract `adedit5.tar`. The installer will unpack it on the server.
3. Using SFTP, transfer only `setup.cgi` and `adedit5.tar` into the same empty directory. Upload the two files side by side. Keep the enclosing folder, ZIP and documentation on your computer.

## 3. Run the installer

Give `setup.cgi` execute permission as directed by your host. Open its URL in your browser, for example `https://example.com/setup.cgi`. Include the installation directory in the URL if you used a subdirectory.

The installer is in Japanese. Check the three permission fields separately. Use your host’s requirements for each one. The numbers in Figure 1 are examples only.

| Installer label | What to check |
| --- | --- |
| ディレクトリ | Directories. The CGI process needs to enter them and create files. |
| 実行ファイル | Executable files. The server must be able to run the CGI scripts. |
| ログファイル | Log files. The CGI process must be able to write to them. |

**Continue only when all three checks pass.** Look just below the permission fields for `HTML動作OK`, `CGI動作OK` and `READ動作OK`. Each `動作OK` means the check passed. If any box is blank or shows an error, confirm the directory and file permissions with your hosting provider before starting setup.

1. Under **設置URL(管理URL)**, check the admin host and installation path. Under **公開URL**, enter the public host and path, or leave the fields blank if both URLs are the same.
2. Check **管理フォルダ名** (admin folder). The default is `cmsPanel`. If you choose a different name, use letters, digits, hyphens or underscores without slashes.
3. Open the **local copy** of `setup.cgi` in a text editor. Find `セキュリティーキー` near the top. Copy the value assigned to `$pass` without the quotation marks and enter it in **セキュリティーキー** (setup security key) in the browser.
4. Select **セットアップ開始** (Start setup) once. Wait for the completion page.

<img src="https://github.com/user-attachments/assets/0c0345d7-e74e-42d1-bbab-c4ad9aa9de5c" width="554" alt="Japanese installer with all three checks passing (HTML動作OK, CGI動作OK, READ動作OK), the empty security key field and the Start setup button">

*Figure 1. All three checks in the green outline show 動作OK. Use the permission values your host specifies.*

## 4. Sign in and finish setup

> [!WARNING]
> **Change the default password immediately after your first sign-in.** The v5.2.0 credentials below are public. Anyone who can reach the admin panel can sign in while these defaults are active. Keep access restricted until you have changed the password and verified that the new one works.

1. Select **管理画面へ進む** (Open the admin panel) on the completion page. Bookmark the actual sign-in URL. For the default folder at the site root, it ends in `/cmsPanel/index.cgi`. Your folder name may differ.
2. Once installation has completed, remove both `setup.cgi` and `adedit5.tar` from the server using SFTP. Keep your local package.
3. On the sign-in page, select **English** under **Language**. For a fresh installation of **v5.2.0**, enter the following defaults and select **Sign in**. The setup security key from step 3 is for the installer only.

   - **Username** — `adminuser`
   - **Password** — `password`

4. Open **User settings**. Under **Registered users**, select **Edit user** for the initial administrator. Enter a new, unique password in **New password** and select **Save changes**. Store the new password securely. Sign out and sign back in with it before lifting any access restrictions.

## 5. Save system settings and verify

Before editing any content, apply the executable permissions to the CGI scripts in each content directory.

1. Open **System settings** in the left menu.
2. Leave all values unchanged. Scroll down to **Save system settings** beside **Reset** and select it **once**. Wait for the settings page to return. Skip the separate **System update** section, which installs software updates.

<img src="https://github.com/user-attachments/assets/84c04fe6-2dca-41ea-9d33-2fcb111526d7" width="394" alt="English System settings heading and the Save system settings button immediately to the left of Reset">

*Figure 2. On first sign-in, select Save system settings once without changing any values.*

Under **Contents**, find **/info/** (お知らせ, News) and select **Edit**. When **Article editor** opens with the **New article** form, setup is complete. You can leave without saving or publishing a test article.

## Troubleshooting

- **The installer does not open.** Check the URL, CGI support, execute permission on `setup.cgi`, the Perl path on its first line and the required Perl modules. Ask your host to check the server error log if the problem persists.
- **Sign-in works, but Edit or Config returns HTTP 500.** First complete [step 5](#5-save-system-settings-and-verify), wait for processing to finish and try again. If the error continues, ask your host to check the CGI error log and permissions for that directory. HTTP 500 can have other causes.
