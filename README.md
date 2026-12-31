<p align="center"><img src="pictures/logo.png" width="96" alt="Organice logo: four rounded squares, green and dark"></p>

<h1 align="center">Organice</h1>

<p align="center"><b>Organise everything in just one click,<br>whether it's a photo, video, document or audio.</b></p>

<p align="center"><a href="https://github.com/Prawag/organice-download/releases/latest"><b>⬇ Download Organice for Windows</b></a><br>
<sub>Version 1.6 · Windows 10 or 11, 64-bit · 616 MB download · 1.2 GB of free space</sub></p>

<p align="center"><a href="https://www.linkedin.com/feed/update/urn:li:activity:7544129649367302144/"><img src="video/cover.jpg" width="270" alt="Cover of the launch film: a yellow note that says Organise everything in just one click"></a><br>
<a href="https://www.linkedin.com/feed/update/urn:li:activity:7544129649367302144/"><b>▶ Watch the launch film on LinkedIn</b></a><br>
<sub>45 seconds, with sound · or download it: <a href="video/Organice-launch-film.mp4?raw=true">small, 9 MB</a> · <a href="video/Organice-launch-film-1080p.mp4?raw=true">full quality, 25 MB</a> · <a href="video/Organice-launch-film.srt">captions</a></sub></p>

## Why I made it

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#FFFFFF","primaryTextColor":"#16191F","primaryBorderColor":"#C9CDD3","lineColor":"#8A919C","tertiaryColor":"#F3F4F5","clusterBkg":"#F3F4F5","clusterBorder":"#DADDE1","edgeLabelBackground":"#FFFFFF","titleColor":"#16191F"}}}%%
flowchart TD
  A["<b>My SSD</b><br/>50,000+ media files in<br/>folders inside folders"] --> B{"Is there<br/>a tool?"}
  B -->|"most I found"| C["Paid"]
  B -->|"or"| D["Only for photos"]
  C --> E["So I made<br/><b>Organice</b>"]:::go
  D --> E
  E --> G["<b>56,371 files</b><br/>organised on my<br/>own laptop"]:::f
  classDef f fill:#FFEBC4,stroke:#DBA23F,color:#16191F
  classDef go fill:#0B7A67,stroke:#0B7A67,color:#FFFFFF
  classDef soft fill:#E3F1EE,stroke:#0B7A67,color:#16191F
  classDef dark fill:#16191F,stroke:#8A919C,color:#FFFFFF
```

## One click

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#FFFFFF","primaryTextColor":"#16191F","primaryBorderColor":"#C9CDD3","lineColor":"#8A919C","tertiaryColor":"#F3F4F5","clusterBkg":"#F3F4F5","clusterBorder":"#DADDE1","edgeLabelBackground":"#FFFFFF","titleColor":"#16191F"}}}%%
flowchart TD
  A["Pick a drive<br/>or a folder"] --> B["<b>Click once</b>"]:::go
  B --> C["Organice looks at<br/>every file, however<br/>deep it is"]
  C --> D["Every file gets a place<br/>in one folder called<br/><b>Organized</b>"]:::f
  D --> E{"Do you<br/>like it?"}
  E -->|yes| G["Done"]:::soft
  E -->|no| H["<b>Undo</b><br/>and the files go back"]:::go
  classDef f fill:#FFEBC4,stroke:#DBA23F,color:#16191F
  classDef go fill:#0B7A67,stroke:#0B7A67,color:#FFFFFF
  classDef soft fill:#E3F1EE,stroke:#0B7A67,color:#16191F
  classDef dark fill:#16191F,stroke:#8A919C,color:#FFFFFF
```

It asks no questions while it sorts.

![Sorting, with files flying to their folders](pictures/02-sorting.jpg)

## Where your files go

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#FFFFFF","primaryTextColor":"#16191F","primaryBorderColor":"#C9CDD3","lineColor":"#8A919C","tertiaryColor":"#F3F4F5","clusterBkg":"#F3F4F5","clusterBorder":"#DADDE1","edgeLabelBackground":"#FFFFFF","titleColor":"#16191F"}}}%%
flowchart LR
  O(["<b>Organized</b>"]):::go
  O --> P["Photos"]:::f
  O --> S["Screenshots"]:::f
  O --> V["Videos"]:::f
  O --> A["Audio"]:::f
  O --> D["Documents"]:::f
  O --> X["Everything else"]:::f
  P --> P1["people, group photos, app,<br/>place, what they show, date"]
  S --> S1["payments, shopping,<br/>travel, study, chats"]
  V --> V1["people, app,<br/>place, date"]
  A --> A1["music by artist, voice notes<br/>by what is said, calls"]
  D --> D1["bills, tickets, IDs, study,<br/>or by type, such as PDF"]
  X --> X1["archives, fonts, code,<br/>design files, exact copies"]
  classDef f fill:#FFEBC4,stroke:#DBA23F,color:#16191F
  classDef go fill:#0B7A67,stroke:#0B7A67,color:#FFFFFF
  classDef soft fill:#E3F1EE,stroke:#0B7A67,color:#16191F
  classDef dark fill:#16191F,stroke:#8A919C,color:#FFFFFF
```

**How a photo finds its folder.** The first clear answer wins.

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#FFFFFF","primaryTextColor":"#16191F","primaryBorderColor":"#C9CDD3","lineColor":"#8A919C","tertiaryColor":"#F3F4F5","clusterBkg":"#F3F4F5","clusterBorder":"#DADDE1","edgeLabelBackground":"#FFFFFF","titleColor":"#16191F"}}}%%
flowchart TD
  A(["A photo"]):::go --> Q5{"Known faces?"}
  Q5 -->|one| R4["<b>People</b> / name"]:::f
  Q5 -->|several| R5["<b>Group photos</b>"]:::f
  Q5 -->|none| Q6{"Which app did it<br/>come through?"}
  Q6 -->|known| R6["<b>Photos</b> / app"]:::f
  Q6 -->|not known| Q7{"Taken where?"}
  Q7 -->|known| R10["<b>Photos</b> / Places / town"]:::f
  Q7 -->|not known| Q8{"What does it show?"}
  Q8 -->|clear| R11["<b>Photos</b> / Food and drinks,<br/>Mountains and hills ..."]:::f
  Q8 -->|not clear| R12["<b>Photos</b> / year / month"]:::f
  classDef f fill:#FFEBC4,stroke:#DBA23F,color:#16191F
  classDef go fill:#0B7A67,stroke:#0B7A67,color:#FFFFFF
  classDef soft fill:#E3F1EE,stroke:#0B7A67,color:#16191F
  classDef dark fill:#16191F,stroke:#8A919C,color:#FFFFFF
```

**How a face becomes a folder.** Organice doesn't know who somebody is. It only sees that faces look alike.

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#FFFFFF","primaryTextColor":"#16191F","primaryBorderColor":"#C9CDD3","lineColor":"#8A919C","tertiaryColor":"#F3F4F5","clusterBkg":"#F3F4F5","clusterBorder":"#DADDE1","edgeLabelBackground":"#FFFFFF","titleColor":"#16191F"}}}%%
flowchart TD
  A["Finds faces<br/>in your photos"] --> B["Puts faces that look<br/>alike together"]
  B --> C["<b>Person 1</b>"]:::f
  C --> D["You type a name.<br/>The folder gets it too"]:::go
  D --> E["Wrong face? Take it out.<br/>Same person twice? Join."]
  E -.->|"it remembers<br/>your answer"| B
  classDef f fill:#FFEBC4,stroke:#DBA23F,color:#16191F
  classDef go fill:#0B7A67,stroke:#0B7A67,color:#FFFFFF
  classDef soft fill:#E3F1EE,stroke:#0B7A67,color:#16191F
  classDef dark fill:#16191F,stroke:#8A919C,color:#FFFFFF
```

| ![A person's page](pictures/05-person.jpg) | ![Documents](pictures/10-documents.jpg) |
|---|---|
| **People** | **Documents** by what they are about |
| ![Memories](pictures/09-memory-photo.jpg) | ![After an undo](pictures/12-after-undo.jpg) |
| **Memories** plays your photos and videos as stories | **After an undo** |

<sub>All people, photos and files in the app pictures are invented.</sub>

## Install it

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#FFFFFF","primaryTextColor":"#16191F","primaryBorderColor":"#C9CDD3","lineColor":"#8A919C","tertiaryColor":"#F3F4F5","clusterBkg":"#F3F4F5","clusterBorder":"#DADDE1","edgeLabelBackground":"#FFFFFF","titleColor":"#16191F"}}}%%
flowchart TD
  A["Download<br/><b>Organice-Setup-1.6.exe</b>"]:::go --> B["Double-click it"]
  B --> C{"Does Windows<br/>show a warning?"}
  C -->|no| I["Click <b>Install</b>"]
  C -->|"Windows protected your PC"| D{"Did you get the file<br/>from this page?"}
  D -->|yes| E["<b>More info</b>, then<br/><b>Run anyway</b>"]
  D -->|no| X["Stop. Delete it and<br/>download it here"]:::dark
  E --> I
  C -->|"Smart App Control<br/>blocked it"| Y["It can't be installed on<br/>this computer for now.<br/>Leave that protection on"]:::dark
  I --> J["Click <b>Start Organice</b>"]
  J --> K["Try a small folder<br/>of <b>copied</b> files first"]:::f
  K --> L["Then your big drive"]:::soft
  click A "https://github.com/Prawag/organice-download/releases/latest"
  classDef f fill:#FFEBC4,stroke:#DBA23F,color:#16191F
  classDef go fill:#0B7A67,stroke:#0B7A67,color:#FFFFFF
  classDef soft fill:#E3F1EE,stroke:#0B7A67,color:#16191F
  classDef dark fill:#16191F,stroke:#8A919C,color:#FFFFFF
```

You don't need an administrator password or any other program. As with any app that moves files, keep a backup of what matters to you.

**Why is there a warning?**

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#FFFFFF","primaryTextColor":"#16191F","primaryBorderColor":"#C9CDD3","lineColor":"#8A919C","tertiaryColor":"#F3F4F5","clusterBkg":"#F3F4F5","clusterBorder":"#DADDE1","edgeLabelBackground":"#FFFFFF","titleColor":"#16191F"}}}%%
flowchart LR
  A["Windows doesn't<br/>know a new app"] --> B{"Is it digitally<br/>signed?"}
  B -->|"yes, by a paid<br/>certificate"| C["Fewer warnings"]:::soft
  B -->|"Organice: not yet"| D["Warning"]:::dark
  E["A certificate costs a few<br/>hundred dollars a year.<br/>I haven't bought one"]:::f --> D
  classDef f fill:#FFEBC4,stroke:#DBA23F,color:#16191F
  classDef go fill:#0B7A67,stroke:#0B7A67,color:#FFFFFF
  classDef soft fill:#E3F1EE,stroke:#0B7A67,color:#16191F
  classDef dark fill:#16191F,stroke:#8A919C,color:#FFFFFF
```

**Check that you have the original file.** Open PowerShell in your Downloads folder:

```powershell
Get-FileHash .\Organice-Setup-1.6.exe
```

```
BD71F600801621ECC41A7041DEEDBE0B06B55141594998C795E4B857AA30878C
```

If the result is different, don't open the file.

## Does it take my data?

No. Everything happens on your computer.

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#FFFFFF","primaryTextColor":"#16191F","primaryBorderColor":"#C9CDD3","lineColor":"#8A919C","tertiaryColor":"#F3F4F5","clusterBkg":"#F3F4F5","clusterBorder":"#DADDE1","edgeLabelBackground":"#FFFFFF","titleColor":"#16191F"}}}%%
flowchart LR
  subgraph PC["YOUR COMPUTER"]
    direction LR
    A[("Your files")]:::f <--> B["<b>Organice</b>"]:::go
    B <--> C["AI models,<br/>already inside the app"]
    B <--> D[("What it remembers:<br/>names, places,<br/>small previews")]
  end
  PC x-. "nothing is uploaded" .-x N["Internet"]
  style N fill:#F3F4F5,stroke:#8A919C,color:#565C66,stroke-dasharray:4 4
  classDef f fill:#FFEBC4,stroke:#DBA23F,color:#16191F
  classDef go fill:#0B7A67,stroke:#0B7A67,color:#FFFFFF
  classDef soft fill:#E3F1EE,stroke:#0B7A67,color:#16191F
  classDef dark fill:#16191F,stroke:#8A919C,color:#FFFFFF
```

**Check it yourself:**

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#FFFFFF","primaryTextColor":"#16191F","primaryBorderColor":"#C9CDD3","lineColor":"#8A919C","tertiaryColor":"#F3F4F5","clusterBkg":"#F3F4F5","clusterBorder":"#DADDE1","edgeLabelBackground":"#FFFFFF","titleColor":"#16191F"}}}%%
flowchart LR
  A["Turn off<br/>your Wi-Fi"]:::dark --> B["Install"] --> C["Sort"] --> D["Undo"] --> E["It all works<br/>without internet"]:::go
  classDef f fill:#FFEBC4,stroke:#DBA23F,color:#16191F
  classDef go fill:#0B7A67,stroke:#0B7A67,color:#FFFFFF
  classDef soft fill:#E3F1EE,stroke:#0B7A67,color:#16191F
  classDef dark fill:#16191F,stroke:#8A919C,color:#FFFFFF
```

There is no account and no sign-in. What Organice remembers is in `%LOCALAPPDATA%\Organice`.

## Can I lose a file?

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#FFFFFF","primaryTextColor":"#16191F","primaryBorderColor":"#C9CDD3","lineColor":"#8A919C","tertiaryColor":"#F3F4F5","clusterBkg":"#F3F4F5","clusterBorder":"#DADDE1","edgeLabelBackground":"#FFFFFF","titleColor":"#16191F"}}}%%
flowchart TD
  A(["Organice wants<br/>to move a file"]):::go --> B["First it writes<br/>the move down"]
  B --> C{"Is the name<br/>already taken?"}
  C -->|yes| D["The file gets a number.<br/>Nothing is overwritten"]
  C -->|no| E["The file is moved"]:::f
  D --> E
  E --> F{"What do<br/>you want?"}
  F -->|"keep it"| G["Done"]:::soft
  F -->|"go back"| H["<b>Undo</b>, for the whole sort<br/>or one file"]:::soft
  F -->|"delete it"| I["Recycle Bin.<br/>Only if you ask"]:::soft
  classDef f fill:#FFEBC4,stroke:#DBA23F,color:#16191F
  classDef go fill:#0B7A67,stroke:#0B7A67,color:#FFFFFF
  classDef soft fill:#E3F1EE,stroke:#0B7A67,color:#16191F
  classDef dark fill:#16191F,stroke:#8A919C,color:#FFFFFF
```

## What is inside the 616 MB

Most of it is the AI models. They are in the download so that nothing has to be sent to the internet.

```mermaid
%%{init: {"theme":"base","themeVariables":{"pie1":"#0B7A67","pie2":"#F0BE62","pie3":"#7FD6C5","pie4":"#565C66","pie5":"#CDD1D6","pie6":"#FFDEA1","pie7":"#8A919C","pieStrokeColor":"#FFFFFF","pieOuterStrokeColor":"#C9CDD3","pieOpacity":"1","pieSectionTextColor":"#FFFFFF","pieSectionTextSize":"0px","pieTitleTextColor":"#8A919C","pieLegendTextColor":"#8A919C"}}}%%
pie showData title Megabytes in the setup file
  "Listening to recordings" : 283
  "Libraries" : 95
  "Knowing what a picture shows" : 85
  "Recognising faces" : 81
  "Reading text in pictures" : 27
  "Graphics card support" : 24
  "Python" : 15
```

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#FFFFFF","primaryTextColor":"#16191F","primaryBorderColor":"#C9CDD3","lineColor":"#8A919C","tertiaryColor":"#F3F4F5","clusterBkg":"#F3F4F5","clusterBorder":"#DADDE1","edgeLabelBackground":"#FFFFFF","titleColor":"#16191F"}}}%%
flowchart LR
  P["Photos"]:::f --> F["Face model"] --> F1["People"]
  P --> L["Picture model"] --> L1["What it shows"]
  S["Screenshots"]:::f --> T["Text model"] --> T1["Search and topics"]
  D["Documents"]:::f --> W["The words inside"] --> T1
  R["Recordings"]:::f --> H["Speech model<br/>Hindi and English"] --> H1["Text you can search"]
  classDef f fill:#FFEBC4,stroke:#DBA23F,color:#16191F
  classDef go fill:#0B7A67,stroke:#0B7A67,color:#FFFFFF
  classDef soft fill:#E3F1EE,stroke:#0B7A67,color:#16191F
  classDef dark fill:#16191F,stroke:#8A919C,color:#FFFFFF
```

Every part made by others is listed with its licence in [THIRD-PARTY.md](THIRD-PARTY.md).

## Good to know

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#FFFFFF","primaryTextColor":"#16191F","primaryBorderColor":"#C9CDD3","lineColor":"#8A919C","tertiaryColor":"#F3F4F5","clusterBkg":"#F3F4F5","clusterBorder":"#DADDE1","edgeLabelBackground":"#FFFFFF","titleColor":"#16191F"}}}%%
flowchart LR
  A(["Good to know"]):::go
  A --> B["It can make mistakes"] --> B1["It may mix up people<br/>who look alike. Take the<br/>face out, or undo"]
  A --> C["Private is not encrypted"] --> C1["It hides files behind a PIN"]
  A --> D["Voice notes"] --> D1["Good for searching,<br/>not word for word"]
  A --> E["Hindi in screenshots"] --> E1["Can't be read yet"]
  A --> G["Windows only"] --> G1["No Mac or phone version"]
  classDef f fill:#FFEBC4,stroke:#DBA23F,color:#16191F
  classDef go fill:#0B7A67,stroke:#0B7A67,color:#FFFFFF
  classDef soft fill:#E3F1EE,stroke:#0B7A67,color:#16191F
  classDef dark fill:#16191F,stroke:#8A919C,color:#FFFFFF
```

## The design

Everything the app is made of: 14 colours, 11 text styles, 35 icons and 34 interface parts, with their states. All faces and pictures are drawn.

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#FFFFFF","primaryTextColor":"#16191F","primaryBorderColor":"#C9CDD3","lineColor":"#8A919C","tertiaryColor":"#F3F4F5","clusterBkg":"#F3F4F5","clusterBorder":"#DADDE1","edgeLabelBackground":"#FFFFFF","titleColor":"#16191F"}}}%%
flowchart LR
  A(["design/"]):::go --> B["<b>tokens</b><br/>tokens.json, tokens.css"]:::f
  A --> C["<b>svg/icons</b><br/>35 icons"]:::f
  A --> D["<b>svg/components</b><br/>34 parts"]:::f
  A --> E["<b>svg/pictures, svg/faces</b><br/>12 drawings"]:::f
  B --> S["Every screen<br/>of Organice"]:::soft
  C --> D
  E --> D
  D --> S
  classDef f fill:#FFEBC4,stroke:#DBA23F,color:#16191F
  classDef go fill:#0B7A67,stroke:#0B7A67,color:#FFFFFF
  classDef soft fill:#E3F1EE,stroke:#0B7A67,color:#16191F
  classDef dark fill:#16191F,stroke:#8A919C,color:#FFFFFF
```

[![The component library: colours, icons, drawings, buttons, folders, cards and navigation](design/component-library.png)](design/component-library.png)

Open the files in the [design folder](design). The SVG files can be dragged straight into Figma.

## Remove it, or get help

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#FFFFFF","primaryTextColor":"#16191F","primaryBorderColor":"#C9CDD3","lineColor":"#8A919C","tertiaryColor":"#F3F4F5","clusterBkg":"#F3F4F5","clusterBorder":"#DADDE1","edgeLabelBackground":"#FFFFFF","titleColor":"#16191F"}}}%%
flowchart TD
  A{"What do<br/>you need?"} -->|"remove it"| B["Settings"] --> C["Apps, then<br/>Installed apps"] --> D["Organice,<br/><b>Uninstall</b>"] --> E["Your own files<br/>are not touched"]:::soft
  A -->|"help"| F["Open an issue<br/>on this page"]:::go --> G["Tell me your<br/>Windows version<br/>and what happened"] --> H["Issues are public:<br/>no private photos<br/>or documents"]:::f
  click F "https://github.com/Prawag/organice-download/issues"
  classDef f fill:#FFEBC4,stroke:#DBA23F,color:#16191F
  classDef go fill:#0B7A67,stroke:#0B7A67,color:#FFFFFF
  classDef soft fill:#E3F1EE,stroke:#0B7A67,color:#16191F
  classDef dark fill:#16191F,stroke:#8A919C,color:#FFFFFF
```

[Open an issue](https://github.com/Prawag/organice-download/issues)

---

<sub>© 2026 Prawag. All rights reserved for the app, the film and the design. The app's source code is not published here. The parts made by others have their own licences, see [THIRD-PARTY.md](THIRD-PARTY.md).</sub>
