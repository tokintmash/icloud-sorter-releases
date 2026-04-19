# iCloud Photo Sorter Releases

This repository hosts public release builds of **iCloud Photo Sorter** for Windows.

iCloud Photo Sorter helps organize photos already synced by **iCloud for Windows** by matching local files to your iCloud album metadata and moving them into album-named folders.

## What This Repo Is For

This repository is used only for:

- public release downloads
- release notes
- packaged Windows builds

It does **not** contain the application source code.

## Download

Go to the [Releases](../../releases) page and download the latest `.zip` file from the newest release.

After downloading:

1. Extract the `.zip`
2. Open the extracted folder
3. Run `iCloudPhotoSorter.exe`

## Before You Use It

Make sure all of the following are true:

- You are on **Windows 10 or Windows 11**
- **iCloud for Windows** is installed
- Your photos have already been synced locally by iCloud for Windows
- You understand the app **moves files in place** inside your local iCloud Photos folder

This tool does **not** download your photos from iCloud during sorting.

## Important Notes

- The app uses your Apple login and may require **two-factor authentication**
- Files are moved locally to album folders based on iCloud album metadata
- If a file cannot be found locally, it is skipped and reported as an error
- If the same file belongs to multiple albums, the current MVP behavior is to move it to the first album processed
- You should make a backup before reorganizing a large photo library

## Support

If you need help, use the support/contact link provided on the website or in the release notes.

## Disclaimer

This is an **unofficial** tool and is **not affiliated with Apple**.

Use at your own risk, and always keep a backup of important photos before bulk reorganization.
