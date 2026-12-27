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
3. Check the Perl path on the first line of `setup.cgi` against your host’s instructions. Change it only if your host requires a different path.
4. Using SFTP, transfer only `setup.cgi` and `adedit5.tar` into the same empty directory. Upload the two files side by side. Keep the enclosing folder, ZIP and documentation on your computer.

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
3. If you plan to send email or resize images, check the paths under **sendmailのパス** and **convertのパス** against your host’s documentation.

<img src="https://github.com/user-attachments/assets/ff9b535f-b3bb-4af4-88e1-1519584a145f" width="750" alt="Full Japanese installer for a new installation. The three permission checks appear near the top, and the security key field and Start setup button are at the bottom.">

*Figure 1. New installation. Check all three status messages near the top. The permission values and server paths shown here are examples.*

### Where do I find the setup security key?

1. On your computer, open the same `setup.cgi` you uploaded in a text editor. You can read the key without editing the file.
2. Find `$pass` on **line 19 in v5.2.0**. If the line number differs, search for `★セキュリティーキー` and look on the next line. Copy **only the text between the quotes** to the right of `$pass`. Leave out the quotes and the trailing semicolon.

   <img src="https://github.com/user-attachments/assets/9cfdf820-5f34-4ef3-b2ad-34ab280be738" width="760" alt="setup.cgi v5.2.0 open in TeraPad. Line 18 labels the setup security key and line 19 assigns the quoted value to $pass.">

   *Figure 2. In your own copy of `setup.cgi`, copy the text between the quotes on line 19.*

3. Return to your browser. Paste the key into **セキュリティーキー** (setup security key) near the bottom of the installer. This key is separate from the administrator password.

   If the installer displays **管理画面のログインパスワードを入力してください**, it has found existing administrator information and expects the current administrator password. If you intended a fresh installation, stop here and check that the installation URL points to the empty directory you prepared.

4. Select **セットアップ開始** (Start setup) **once** and wait for the completion page.

## 4. Sign in and finish setup

> [!WARNING]
> **Change the default password immediately after your first sign-in.** The v5.2.0 credentials below are public. Anyone who can reach the admin panel can sign in while these defaults are active. Keep access restricted until you have changed the password and verified that the new one works.

1. Select **管理画面へ進む** (Open the admin panel) on the completion page. Bookmark the actual sign-in URL. For example, if you installed at `https://example.com/` and kept the default folder name, open `https://example.com/cmsPanel/` to reach `/cmsPanel/index.cgi`. If you chose a different folder name, use it in the URL.
2. **Immediately after setup, delete both `setup.cgi` and `adedit5.tar` from the installation directory on the server** using SFTP. The key shipped with the package is public. Keep your local copies on your computer.
3. On the sign-in page, select **English** under **Language**. For a fresh installation of **v5.2.0**, enter the following defaults and select **Sign in**. The setup security key from step 3 is for the installer only.

   - **Username** — `adminuser`
   - **Password** — `password`

4. Open **User settings**. Under **Registered users**, select **Edit user** for the initial administrator. Enter a new, unique password in **New password** and select **Save changes**. Store the new password securely. Sign out and sign back in with it to verify access. Remove any unused administrator accounts before lifting access restrictions.

## 5. Save system settings and verify

Before opening **Edit** or **Config** for any content, save the system settings once to apply executable permissions to the CGI scripts in each content directory.

1. Open **System settings** in the left menu.
2. Leave all values unchanged. Scroll down to **Save system settings** beside **Reset** and select it **once**. Wait for the settings page to return. Skip the separate **System update** section, which installs software updates.

<img src="https://github.com/user-attachments/assets/84c04fe6-2dca-41ea-9d33-2fcb111526d7" width="394" alt="English System settings heading and the Save system settings button immediately to the left of Reset">

*Figure 3. On first sign-in, select Save system settings once without changing any values.*

Under **Contents**, find **/info/** (お知らせ, News) and select **Edit**. When **Article editor** opens with the **New article** form, setup is complete. You can leave without saving or publishing a test article.

## Troubleshooting

- **The installer does not open.** Check the URL, CGI support, execute permission on `setup.cgi`, the Perl path on its first line and the required Perl modules. Ask your host to check the server error log if the problem persists.
- **Sign-in works, but Edit or Config returns HTTP 500.** First complete [step 5](#5-save-system-settings-and-verify), wait for processing to finish and try again. If the error continues, ask your host to check the CGI error log and permissions for that directory. HTTP 500 can have other causes.
