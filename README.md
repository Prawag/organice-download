<p align="center"><img src="pictures/logo.png" width="96" alt="Organice logo: four rounded squares, green and dark"></p>

<h1 align="center">Organice</h1>

<p align="center"><b>Organise everything in just one click,<br>whether it's a photo, video, document or audio.</b></p>

<p align="center">A Windows app that works offline. Your files stay on your computer, and every sort can be undone.</p>

<p align="center"><a href="https://github.com/Prawag/organice-download/releases/latest"><b>⬇ Download Organice for Windows</b></a><br>
<sub>Version 1.6 · Windows 10 or 11, 64-bit · 616 MB download · 1.2 GB of free space</sub></p>

![The first page of Organice](pictures/01-start.jpg)

## Why I made it

My SSD had more than 50,000 media files on it, buried in folders inside folders inside folders. Going through every folder by hand was painful. Most of the tools I found were paid, or only worked for photos. So I made my own.

I tested it on my own laptop first: **56,371 files**, organised.

## What it does

You pick a drive or a folder and click once. Organice looks at every file, however deep it is buried, and moves it into clear folders inside one folder called `Organized`.

| Your files | Where they go |
|---|---|
| **Photos** | By the people in them, the app they came through, the place, what they show, or the date |
| **Group photos** | A folder of their own |
| **Screenshots** | By what they are about: payments, shopping, travel, study, chats |
| **Videos** | By person, app, place or date |
| **Audio** | Music by artist, voice notes by what is said, call recordings |
| **Documents** | By the words inside: bills, tickets, contracts, study. Or by type: PDF, Word, spreadsheets |
| **Everything else** | Archives, fonts, code, design files and more. Exact copies go to `Duplicates` |

- **No questions** while it sorts.
- **Undo** puts every file back where it was.
- **Nothing is deleted** unless you ask, and then it goes to the Recycle Bin.
- **Search** by the words inside documents and screenshots.
- **Name a person once**, and their folder gets that name.
- **Memories** plays your photos and videos as short stories.

| | |
|---|---|
| ![Sorting](pictures/02-sorting.jpg) | ![A person's page](pictures/05-person.jpg) |
| **Sorting:** watch the files go to their folders | **People:** everyone gets a page |
| ![Documents](pictures/10-documents.jpg) | ![Memories](pictures/09-memory-photo.jpg) |
| **Documents** by what they are about | **Memories** |

<sub>All people, photos and files in these pictures are invented.</sub>

## Install it

1. Open the [download page](https://github.com/Prawag/organice-download/releases/latest) and click **Organice-Setup-1.6.exe**.
2. Double-click the file you downloaded.
3. If Windows shows a blue warning, read the next part first.
4. Click **Install**, then **Start Organice**.

You don't need an administrator password or any other program. Once the file is downloaded, you don't need the internet either.

**First time? Try it on a small folder of copied files.** See how it sorts, press Undo once, and then give it the big drive. As with any app that moves files, keep a backup of what matters to you.

## Windows shows a warning. Why?

You may see a blue window that says **"Windows protected your PC"**. Windows shows it for apps it doesn't know yet. Organice isn't digitally signed: a signing certificate costs a few hundred dollars a year, and I haven't bought one.

To go on, click **More info**, then **Run anyway**. Your browser may also ask if you want to keep the file.

- Only do this for a file you downloaded **from this page**.
- To check that you have the original file, open PowerShell in your Downloads folder and run:

  ```powershell
  Get-FileHash .\Organice-Setup-1.6.exe
  ```

  The result must be:

  ```
  BD71F600801621ECC41A7041DEEDBE0B06B55141594998C795E4B857AA30878C
  ```

- Some Windows 11 computers have **Smart App Control** switched on. It can block unsigned apps without a "Run anyway" button. Organice can't be installed there for now. Please don't switch that protection off just for this.

## Does it take my data?

No. Organice sorts on your own computer and doesn't upload your files.

- There is no account and no sign-in.
- **You can check it yourself:** turn off your Wi-Fi, then install it, sort and undo. It all works without the internet.
- What Organice remembers (names, places, small previews) is kept on your computer, in `%LOCALAPPDATA%\Organice`.

## Good to know

- Organice can make mistakes. It can mix up people who look alike. You can take wrong faces out, move files yourself, or undo the sort.
- **Private** hides files behind a PIN and hides the folder in Windows. It does **not** encrypt them.
- Voice notes are written down in Hindi, English and a mix of both. The text is good enough for searching, not word for word.
- Hindi text inside screenshots can't be read yet.
- It is for Windows only.

## Remove it

Open **Settings → Apps → Installed apps → Organice → Uninstall**. Your own files are not touched.

## Something doesn't work?

[Open an issue](https://github.com/Prawag/organice-download/issues) and tell me your Windows version and what happened. Issues are public, so please don't post private photos or documents.

---

<sub>© 2026 Prawag. This page is for downloading the app; its source code is not published here. The parts made by others, and their licences, are listed in [THIRD-PARTY.md](THIRD-PARTY.md).</sub>
