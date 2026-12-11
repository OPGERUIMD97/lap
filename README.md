# Lap User Guide (English)

> Unofficial English user guide for [Lap](https://github.com/julyx10/lap), the free, local photo manager for Windows, macOS and Linux. Written by [Mc5](https://github.com/OPGERUIMD97), who also made the Dutch translation of Lap. This guide is not part of the Lap project itself.
>
> 🇳🇱 [Nederlandse versie](https://github.com/OPGERUIMD97/lap/tree/handleiding-nl)
>
> 🖥️ Try Lap without installing it: [interactive demo](https://julyx10.github.io/lap/demos/lap/index.html). It runs in your browser with sample photos; **Reset samples** starts over. Some chapters below link straight to the matching panel; if you only change the part after `#` in an open tab, reload the page.
>
> Download Lap: [latest release](https://github.com/julyx10/lap/releases/latest) · Questions or bugs in Lap: [Lap issues](https://github.com/julyx10/lap/issues) · [Lap Q&A](https://github.com/julyx10/lap/discussions)

## Contents

1. [First steps](#1-first-steps)
2. [Adding photos later](#2-adding-photos-later)
3. [Browsing and viewing](#3-browsing-and-viewing)
4. [Organizing](#4-organizing)
5. [Search and people](#5-search-and-people)
6. [Duplicates and similar photos](#6-duplicates-and-similar-photos)
7. [Editing and external apps](#7-editing-and-external-apps)
8. [Library data and backups](#8-library-data-and-backups)
9. [Troubleshooting and FAQ](#9-troubleshooting-and-faq)

---

Lap is a free photo manager that works directly with your own folders: your photos stay where they are and everything runs on your own computer. This guide follows the order in which you get to know Lap, from your first album to backups and frequently asked questions.

Updated for **Lap 0.4.1**. Button and menu names are given as they appear in Lap's English interface.

**Windows, macOS and Linux.** Lap works the same on all three. Keyboard shortcuts are written with **Ctrl**; on a Mac, use **⌘** (Command) instead. Where a key is different on a Mac, this is mentioned. *Right-click* on a Mac means Control-click or a two-finger click. *File manager* means File Explorer (Windows), Finder (macOS) or the file manager of your Linux system.

## 1. First steps

In Lap, an **album** is simply a folder on your computer, external drive or NAS. Lap doesn't copy or move anything; it just keeps track of that folder.

### Choosing a language

On first launch, Lap automatically uses your computer's language. You can pick another language on the welcome screen, or later under **Settings → General → Language & region** [🖥️](https://julyx10.github.io/lap/demos/lap/index.html#settings=general). This is also where you set the **Date & time format**: **Follow system** (default; follows your computer's region settings, and on Windows also your own custom date format) or **Follow app language**.

### Light or dark

Under **Settings → General → Appearance → Color mode**, choose **Light**, **Dark** or **Follow system**. With *Follow system*, Lap switches automatically along with your computer's light or dark mode.

### After updating to 0.4.0

Lap converts your library automatically on first launch. Existing albums then re-read the metadata of your files once, to fill in the new fields (title, creator, copyright and so on). This happens in the background; you can keep working.

### Adding your first album

1. On the welcome screen, click **New album**, or open **Albums** in the sidebar and click **+**.
2. Click **Folder** and choose the folder with your photos and videos. Subfolders are included automatically.
3. Optionally give the album a name and description.
4. Want to skip something? In the same window, use **Exclude file types**, **Exclude small images** or **Exclude folders**. The scan preview shows how many files are included.
5. Click **OK**.

Faster: drag a folder from your file manager onto **Albums** in the sidebar and drop it on **Drag a folder to add**. Lap asks you to pick that folder once more (**Select folder: …**) and then adds it.

To change it later: right-click the album and choose **Edit album…**. **Save & Update** applies the changes.

Albums can't overlap. If `Pictures` is an album, you can't add `Pictures/2024` separately; browse that folder inside the existing album instead.

### Letting Lap scan

After you add an album, Lap scans it in the background in three steps: finding files, generating thumbnails and preparing search. Everything happens on your own computer. Lap also reads metadata that is already in your files or in XMP sidecars, such as ratings, tags and descriptions from another photo program ([see chapter 8](#metadata-from-other-programs)).

- You can start browsing right away. The first scan of a large album can take a while; after that, Lap only processes changes.
- Pause or resume: right-click the album and choose **Pause scanning** or **Scan album**.
- If Lap was closed during a scan, it asks on the next launch whether you want to **Continue**. If one file keeps causing problems, choose **Skip this file and continue**.

### The sidebar

| Section | What you see |
| --- | --- |
| **Library** [🖥️](https://julyx10.github.io/lap/demos/lap/index.html#panel=library) | All files, On this day, favorites, ratings, culling, subjects |
| **Albums** [🖥️](https://julyx10.github.io/lap/demos/lap/index.html#panel=albums) | Your albums with their real folder structure |
| **Smart albums** [🖥️](https://julyx10.github.io/lap/demos/lap/index.html#panel=smart-albums) | Saved views based on rules |
| **Search** | Search by text and description |
| **Calendar** [🖥️](https://julyx10.github.io/lap/demos/lap/index.html#panel=calendar) | Photos by year, month and day |
| **Tags** [🖥️](https://julyx10.github.io/lap/demos/lap/index.html#panel=tags) | Your tags, as a tree with child tags |
| **People** [🖥️](https://julyx10.github.io/lap/demos/lap/index.html#panel=people) | Recognized faces, only when face recognition is enabled |
| **Locations** [🖥️](https://julyx10.github.io/lap/demos/lap/index.html#panel=location) | Photos by place, based on GPS |
| **Cameras** [🖥️](https://julyx10.github.io/lap/demos/lap/index.html#panel=camera) | Photos by camera and lens |

At the top of the sidebar is the name of your **library**, with the number of files in it. Click it to switch or to open **Manage libraries…**. Most people only need one.

Press **Ctrl+B** (on a Mac, **⌘B**) to collapse or expand the panel next to the icons. The icons stay visible. Clicking the icon that is already active does the same. In **Settings → Shortcuts** this is called **Toggle sidebar**.

## 2. Adding photos later

You only need a **new album** for photos in a completely new location. In all other cases, add them to an album you already have, in one of these ways.

### A. Put them in a folder that already belongs to an album

Copy or save the files into that folder with your file manager (File Explorer, Finder or your Linux file manager) or another app. Lap picks them up by itself:

- on startup, Lap checks all album folders for changes;
- as soon as you open that folder under **Albums**, it is checked again.

Want to see them right away? Click **Refresh** in the toolbar, or right-click the album and choose **Scan album**. A **new subfolder** you created outside Lap appears after right-clicking the parent folder → **Refresh folders**. This now also checks the files directly in that folder, including a file you overwrote under the same name.

Lap also recognizes RAW+JPEG/HEIC pairs, Live Photos and XMP sidecars that belong to a photo, VOB videos (from DVDs) and Affinity files (`.af`, `.afphoto`, `.afdesign`, `.afpub`), which you can preview.

### B. Drag or paste into Lap

1. Open **Albums** and select the album or folder the photos should go into.
2. Drag the files from your file manager into the Lap window and drop them when **Drop files to import** appears.

Lap copies the files into that folder. Pasting works too: copy files in your file manager and paste them into the selected folder with **Ctrl+V**. An image on the clipboard, such as a screenshot, is saved as a new file.

Prefer picking to dragging? Right-click a folder under **Albums** and choose **Import Files…**. Select the files; Lap copies them into that folder and respects the album's exclusions. If a file with the same name is already there, the copy gets a number, for example `IMG_0001(1).jpg`; existing files are never overwritten. **Import Files…** does not compare content, so importing photos that are already in that folder only creates duplicate copies.

### C. Import from a camera or memory card, sorted by date

1. Right-click the album and choose **Import folder…**.
2. Choose the **Source**, for example your SD card, and the **Destination** inside the album.
3. Choose a **Folder layout**: by day (`YYYY/YYYY-MM-DD`), by month, by year, or **Keep folder structure** to copy the source's folders.
4. Click **Import**.

Lap copies the files with their original names and skips files whose content is already in the destination folder. If a different file with the same name is already there, the copy gets a number, for example `IMG_0001(1).jpg`; nothing is overwritten. RAW pairs and XMP sidecars are copied together. The originals on the source are left untouched.

### D. Photos in a new location

Are the photos in a folder that doesn't belong to any album yet, for example on a new drive? Then add that folder as a **New album** ([see chapter 1](#adding-your-first-album)).

## 3. Browsing and viewing

> **Try it in the [demo](https://julyx10.github.io/lap/demos/lap/index.html#panel=albums):** it opens **Albums**. Open the sample album, try the filter, group and sort options in the toolbar, open a photo with **Space** and browse with **←** and **→**, and press **I** for the info panel (try **Customize fields**).

### The thumbnail grid

In the toolbar above the thumbnails you can:

- **filter** by file type: **All**, **Images**, **RAW only** or **Videos** (one choice at a time; the counts in the sidebar and the album covers don't change). The same menu has **Favorites only**;
- **group** by folder, day, month, year, rating, location, camera, lens, file type or culling status;
- **sort** by taken date, created date, modified date, name, size, dimension, duration, random or **Added** (the order in which files were added to Lap);
- open the **Selection** (see Selecting below);
- find **Duplicates** and similar photos (chapter 6) [🖥️](https://julyx10.github.io/lap/demos/lap/index.html#panel=library&view=duplicates);
- show the **Map** [🖥️](https://julyx10.github.io/lap/demos/lap/index.html#view=map);
- show or hide **Info** for the info panel on the right.

Make thumbnails larger or smaller with **=** and **-**. Thumbnail style, scaling and labels are set under **Settings → Layout** [🖥️](https://julyx10.github.io/lap/demos/lap/index.html#settings=grid). Since 0.4.0, large libraries browse much faster: Lap loads the visible thumbnails first.

Does a folder under **Albums** show no files even though it has subfolders with photos? Open the **⋯** menu at the top of **Albums** in the sidebar and turn on **Show files from subfolders**. The same menu sets the **Folder sorting**.

Tags, Locations and Cameras each have their own search box in the sidebar, and you can sort the results directly in the view.

### Selecting

- Click a thumbnail; hold **Ctrl** or **Shift** to select more. Lap switches to selection mode automatically.
- **Ctrl+A** selects all, **Ctrl+D** selects none, **Ctrl+I** inverts the selection.
- In selection mode, a small bar at the top right shows how many files are selected (for example *12 selected*). Click it for the **Selection** panel with bulk actions: favorite, tag, rate, add to a collection, move, copy, delete or create a collage. The status bar at the bottom shows the number of items and their total size.
- You can also start selection mode with the **Selection** button in the toolbar. Exit with the cross in the bar (**Exit selection mode**) or with **Esc**.
- A RAW+JPEG/HEIC pair or a Live Photo counts as one item, also when selecting, dragging, copying and deleting.

### Customizing the status bar

The status bar at the bottom of the window shows the number of items, the total size and details about the current file. Since 0.4.1 you decide which details appear there:

1. Right-click the status bar and choose **Customize Status Bar…**. The same button is under **Settings → General → Interface**, next to **Show status bar**.
2. Tick the fields you want to see: **File name (size)**, **Dimension**, **Folder**, **Album**, **Color information**, **Taken at**, **Camera**, **Lens**, **Exposure** and **Location**.
3. Drag a field by its handle to change the order.

**Restore Defaults** brings you back to just file name, dimensions and folder.

### Dragging files out of Lap

Drag thumbnails from the grid or the viewer to your file manager, your desktop or another app (for example an email). Lap hands over the real files, up to 1000 at a time. This doesn't work for an album on a disconnected drive, or for files that are only stored online in the cloud, because the originals are needed.

Only need the path, for example to paste into another program? Press **Ctrl+Shift+C** (Mac: **⌥⌘C**) or use the **Copy file path** button in the info panel.

### Viewing photos and videos

1. Double-click a thumbnail, or select it and press **Space** for the quick view. Press **Space** again to close it.
2. **←** and **→** go to the previous or next file, **Esc** closes.
3. Zoom with **=** and **-** or the mouse wheel; **Z** toggles between fit to window and actual size.
4. For a video, **Space** pauses or resumes playback.
5. Start a slideshow with the **Slide show** button in the viewer's toolbar. Interval and transition are under **Settings → Viewer** [🖥️](https://julyx10.github.io/lap/demos/lap/index.html#settings=image-view).
6. **F11** (Mac: **⌃⌘F**) toggles fullscreen. Labels with key details, such as rating and favorite, are shown there too.

Hold **Ctrl** or **Shift** while double-clicking to open a separate window. Live Photos and Motion Photos have a *LIVE* or *MOTION* label and play their motion. Hover over a button to see its keyboard shortcut.

**Viewing the focus point:** for many cameras, the viewer can show where the autofocus was. Click **Show AF areas** in the toolbar or press **Alt+A** (Mac: **⌥A**). If the photo has no usable AF data, Lap tells you.

**Comparing photos side by side:** select two to four photos, right-click and choose **Compare…**. With **Link zoom and pan**, you zoom into the same spot in all photos.

### The info panel

Press **I** to show or hide the info panel (**Information**). It is divided into blocks, such as **Organization** (rating, tags, title, description, creator, copyright), **File**, **Capture** (camera, lens and **Exposure**), **Location** and **Other Details** (the original metadata from the file). Click a camera, lens or place to see all photos that share it.

- Choose what you see with **Customize fields**: under **Visible fields**, choose **Default**, **Show all** or **Custom**, and optionally turn on **Automatically hide empty fields**.
- Press **M** (or click **Edit metadata**) to fill in title, headline, description, creator and copyright. [See chapter 4](#description-title-and-other-metadata).
- For a video, click **Change thumbnail** to use a different frame of the video as its thumbnail; click again for the next frame.

### Map

1. Click **Map** in the toolbar [🖥️](https://julyx10.github.io/lap/demos/lap/index.html#view=map). The map shows the photos and videos with a location from the current view, including your filters.
2. Click a cluster to view the photos from that place.
3. Switch between **Standard**, **Satellite** and **Heatmap**.

The map itself is loaded from the internet; your photos are not uploaded. Since 0.4.0, locations from photos taken with vivo and other MediaTek phones also appear correctly on the map.

### Checking sharpness

Turn on **Settings → Viewer → Navigator sharpness grid**. The navigator (the small overview image in the viewer) then highlights the sharp areas of the photo, which helps you pick the sharpest shot in a series.

### RAW photos

For a RAW file, Lap can show the camera's **embedded preview** (fast) or **render** the RAW itself (more accurate). The settings are under **Settings → RAW** [🖥️](https://julyx10.github.io/lap/demos/lap/index.html#settings=raw):

| Setting | Choices |
| --- | --- |
| **Group RAW Pairs** | Shows matching RAW and JPEG/HEIC files (and Live Photos) as a single item |
| **Default display for pairs** | The RAW or the **JPEG / HEIC** |
| **Default preview source** | **Embedded Preview**, **Render RAW** or **Auto Brighten** (rendered and brightened); if one is missing, Lap uses the other |

In the viewer, switch the preview mode per photo with the RAW label or **Alt+R** (Mac: **⌥R**), or show the paired JPEG/HEIC. When you zoom in, Lap renders the RAW at full resolution.

With **Group RAW Pairs** on, a pair behaves as one photo everywhere: when browsing, selecting, importing, dragging, copying and finding duplicates. When deleting, you choose what to remove ([see chapter 4](#renaming-moving-and-deleting-files)).

### Useful keyboard shortcuts

All shortcuts are listed under **Settings → Shortcuts** [🖥️](https://julyx10.github.io/lap/demos/lap/index.html#settings=shortcuts). Since 0.4.0 they follow the letter printed on the key, so they also work on AZERTY, Dvorak or Colemak keyboards. Some shortcuts changed in 0.4.0; those are shown in **bold** in the table.

| Action | Key | On a Mac |
| --- | --- | --- |
| Open / close quick view | Space or Enter / Esc | Space / Esc |
| Previous / next | ← / → | |
| **Actual size / fit to window** | **Z** | |
| **Pause / resume video** | **Space** | |
| Show info | I | |
| Favorite | F | |
| Set / clear rating | 1 – 5 / 0 | |
| Pick / reject / unreviewed | P / X / U | |
| **Same, then go straight to the next photo** | **Shift + F, 0 – 5, P, X or U** | |
| Tags / collections | T / B | |
| **Edit metadata (title, description…)** | **M** | |
| **Edit photo** | **Ctrl+E** | **⌘E** |
| Find related photos | S | |
| **Open in external app** | **Ctrl+Shift+E** | **⇧⌘E** |
| Rename (several files: batch rename) | F2 | Enter |
| **Move in library** | **Ctrl+Shift+M** | **⇧⌘M** |
| **Copy file path** | **Ctrl+Shift+C** | **⌥⌘C** |
| Move to trash | Delete | ⌘⌫ |
| **Delete permanently** | **Shift+Delete** | **⌘⌥⌫** |
| **Show / hide AF areas** | **Alt+A** | **⌥A** |
| **Cycle RAW preview mode** | **Alt+R** | **⌥R** |
| **Fullscreen** | **F11** | **⌃⌘F** |
| Select all | Ctrl+A | ⌘A |
| Toggle sidebar | Ctrl+B | ⌘B |
| Search | Ctrl+/ | ⌘/ |
| Settings | Ctrl+, | ⌘, |

Watch out for old habits: **C** (comment) no longer exists; use **M** for the description. **Shift+P** no longer starts a slideshow, but marks a photo as a pick and moves to the next one; start the slideshow with the **Slide show** button in the viewer. **E** no longer opens the editor; that is now **Ctrl+E**.

## 4. Organizing

> **Try it in the [demo](https://julyx10.github.io/lap/demos/lap/index.html#panel=smart-albums):** it opens **Smart albums** with the samples *Five-star photos* and *Favorite photos*; make your own with **+**. Select a few photos and use the **Selection** panel for favorites, ratings, tags and collections; press **M** to give a photo a title. The [tag tree](https://julyx10.github.io/lap/demos/lap/index.html#panel=tags) and **Rename…** work too. Changes are only kept in your browser.

Everything in this chapter — favorites, ratings, culling, tags, descriptions, collections and smart albums — is stored by Lap in its own library. You can also write favorites, ratings, culling marks, tags and descriptions to XMP sidecars yourself, so other programs can see them too ([see chapter 7](#saving-metadata-to-xmp) and [8](#8-library-data-and-backups)).

### Favorites and ratings

- Press **F** to make a photo a favorite, and again to undo it.
- Press **1** to **5** for stars, **0** to clear the rating.

This works in the grid, in the viewer and on a selection. Hold **Shift** (for example **Shift+F** or **Shift+4**) and Lap jumps straight to the next photo afterwards. You'll find them under **Library** in the sidebar.

### Culling: pick or reject

Culling lets you go through a series of photos quickly and decide what to keep.

1. Open the first photo with **Space**.
2. For each photo press **P** (pick), **X** (reject) or **U** (unreviewed), then **→**. Faster: **Shift+P**, **Shift+X** or **Shift+U** marks the photo and moves straight on to the next one.
3. Then open **Library → Culling** for all **Picks** or **Rejected** photos.
4. To throw away rejected photos: open **Rejected**, select everything with **Ctrl+A** and press **Delete** (Mac: **⌘⌫**).

### Tags

1. Select one or more files and press **T** (or right-click → **Tags…**).
2. Tick existing tags or type a new name. **Show selected tags only** shows just the ticked tags in a long list.
3. View your tags under **Tags** in the sidebar [🖥️](https://julyx10.github.io/lap/demos/lap/index.html#panel=tags).

Since 0.4.0, tags are arranged in a **tree** instead of groups. A tag can have child tags, for example *Family → Grandparents* or *Holidays → 2025 → France*.

- In the tag window (**T**), small buttons appear when you hover over a tag: **New child tag** creates a tag underneath it, **Rename** edits the name directly in the list. Tag names can't contain `,` `;` or `|`.
- In the sidebar, drag a tag to change its order or to move it under another tag; its child tags move with it. Drag it to **Root level** to put it back at the top of the tree.
- Searching and counting include child tags: click *Holidays* and you also see the photos tagged *France*.
- **Delete** on a tag also deletes its child tags. Your photos stay, and a deleted tag doesn't come back when you rescan an album.

Hierarchical keywords from another program, such as digiKam, are imported as a tree, without duplicate tags.

### Description, title and other metadata

What used to be called a *comment* is now called **Description**. Fill it in via right-click → **Description…**. Descriptions are searchable.

Want to fill in several fields at once? Press **M** or click **Edit metadata** in the info panel. You can then fill in **Title**, **Headline**, **Description**, **Creator** (one per line) and **Copyright**. Choose which fields you see with **Customize fields** under **Organization** in the info panel. This works for one photo or for a selection: only the fields you change are updated on every selected photo, and the rest stay as they are. If the photos differ in a field, that box is empty; leave it as it is, and Lap does not change that field. For more than 1000 files, Lap first asks **Confirm bulk operation**. There are no metadata templates.

**Credit**, **Source**, **Usage terms** and **Copyright URL** show under **Other Details** in the info panel when they are already in the file and you enable them with **Customize fields**. You cannot fill in or change these four in Lap, and **Save Metadata to XMP** does not include them.

At first, this information is stored only in Lap. If you want it in the files themselves, use **Save Metadata to XMP** (chapter 7).

### Collections

A collection is a hand-picked set of files from anywhere in your library, for example for a photo book. Nothing is copied or moved.

1. Open **Collections** at the bottom of the sidebar and click **New collection**.
2. Drag files onto the collection, or select them and press **B**.
3. Click a collection to view it. **Remove from Collection** only removes the file from the collection; the file itself stays.

Different order? Open the **⋯** menu at the top of **Collections**, choose **Reorder** and drag the collections by their handles. Click outside the list when you're done.

### Smart albums

A smart album is a saved search that updates itself, for example *5 stars, taken this year, with GPS*.

1. Open **Smart albums** in the sidebar [🖥️](https://julyx10.github.io/lap/demos/lap/index.html#panel=smart-albums) and click **+** (**New smart album**).
2. Enter a name and choose whether files must match **All rules** or **Any rule**.
3. Add rules with **Add rule**: **Folder name**, **File name**, file type, rating, favorite, culling, dates, size, dimensions, orientation, GPS, tag, person, album, collection, camera, lens or location. For long lists (tags, people, cameras, lenses…), type in the **Filter…** box to find the right value quickly.
4. Optionally set **Group**, **Sort** and **Order**, and save.

To reorder your smart albums, use the **⋯** menu at the top of **Smart albums** → **Reorder**; then drag them by their handles and click outside the list when you're done. This works once you have at least two smart albums of your own, and not while you're searching the list.

### Renaming, moving and deleting files

Do this in Lap rather than in your file manager. Lap then updates its catalog right away, keeps tags and ratings attached to the file, and keeps related files together, such as Live Photo videos, RAW+JPEG pairs and XMP sidecars.

| Action | How |
| --- | --- |
| Rename | **F2** (Mac: **Enter**), or right-click → **Rename…** |
| Rename several files at once | select them and press **F2** (Mac: **Enter**): see *Batch rename* below |
| Move within your library | **Ctrl+Shift+M** (Mac: **⇧⌘M**), or right-click → **Move / Copy → Move in library…** |
| Move or copy to a folder outside your library | right-click → **Move / Copy → Move to folder…** or **Copy to folder…** |
| New folder | right-click a folder under **Albums** → **New folder** |
| Move to trash | **Delete** (Mac: **⌘⌫**) |
| Delete permanently | **Shift+Delete** (Mac: **⌘⌥⌫**); Lap always asks for confirmation first |

**Batch rename:** type a new name under **Name**, choose the first number under **Start at** and how many digits the number gets under **Digits** (for example `001`), or **No padding**. The **Preview** shows the **Current name** and the **New name** for each file; the first 100 are shown, but all selected files are renamed.

**Deleting a RAW pair:** Lap asks which files of the pair should go: **Both files**, **RAW only** or **JPEG / HEIC only**.

What the **Delete** key does by default is set under **Settings → Advanced → File deletion → When deleting files**: **Move to trash** (a single file then goes to the trash without asking) or **Delete permanently** (always with confirmation). Lap remembers this choice. If a file can't be moved to the trash, for example on a network drive without a trash, Lap asks whether it may be deleted permanently.

**Removing an album** (right-click → **Remove**) only removes it from Lap. The folder and its files stay on your drive. **Delete folder**, on the other hand, deletes the folder with all files and subfolders in it; just before deleting, Lap checks again that it is the right folder, and refuses to delete an album folder itself or the folder that contains your library.

## 5. Search and people

> **Try it in the [demo](https://julyx10.github.io/lap/demos/lap/index.html#panel=people):** it opens **People** with a sample person. Type a word in **Search**; the demo shows fixed sample results, because no search model runs there. The [**Tags** tree](https://julyx10.github.io/lap/demos/lap/index.html#panel=tags) works as described below; open [search settings](https://julyx10.github.io/lap/demos/lap/index.html#settings=search) this way.

All search features run on your own computer; nothing is sent to an online service.

### Searching by description

1. Open **Search** in the sidebar, or press **Ctrl+/**.
2. Type what you're looking for, for example `dog on the beach` or `red car`.
3. Lap shows **Visual matches** (photos that look like your description) and **Text matches** (file names, descriptions and metadata such as creator, copyright and software containing your words).

Searching by description only works once an album has finished *Preparing search*. Too many or too few results? Adjust **Settings → Search → Search similarity**: *Strict* gives fewer but better matches, *Broad* gives more.

### Subjects

Under **Library → Subjects** you'll find fixed categories: Family, Portraits, Kids, Pets, Food, Sports, Landscape and Night. These aren't tags: each subject is a saved search by description that Lap runs on your own computer. That's why **Sports** shows cyclists and runners, while searching for the single word `sports` may find nothing.

Tip: in **Search**, describe what's in the photo, such as `people cycling on a road` or `dog running on the beach`, rather than a single general word.

### Searching in other languages

The default model understands **English only**. To search in one of 50+ other languages:

1. Open **Settings → Search** [🖥️](https://julyx10.github.io/lap/demos/lap/index.html#settings=search).
2. Under **Choose model**, select **Multilingual**.
3. Confirm the download; this is a one-time download of a few hundred megabytes. If your connection drops or you close Lap, the download resumes later where it left off.
4. Restart Lap once the model is ready.

### Searching by tag

Click a tag under **Tags** in the sidebar to see its photos. A tag with child tags also shows the photos of all its child tags, and the number next to it includes them. Use the search box above the list (**Search tags**) to find a tag quickly; hover over a long tag name to see its full path.

### Finding related photos

Select a photo and press **S** (or right-click → **Find related photos**) for photos that resemble it: the same place, a series or edited versions.

### People (face recognition)

Face recognition is **off by default** and still in beta.

1. Open **Settings → Search** [🖥️](https://julyx10.github.io/lap/demos/lap/index.html#settings=search) and, under **People search**, turn on **Enable face recognition**. **People** now appears in the sidebar.
2. Open **People** [🖥️](https://julyx10.github.io/lap/demos/lap/index.html#panel=people), click the **⋯** menu at the top and choose **Index faces**. For large libraries this takes a while; you can keep working.
3. Click a person to see their photos. Use the **⋯** menu next to a person to give them a name.

Are different people being merged, or is one person split across several groups? Adjust the **Clustering threshold** under **People search** and start again with **Reset index**, then **Index faces**.

### Excluding folders from search

Right-click a folder under **Albums** and choose **Exclude from search**, for example for a folder of screenshots. **Include in search** reverses this. Since 0.4.0 this is fast even in large libraries.

## 6. Duplicates and similar photos

> **Try it in the [demo](https://julyx10.github.io/lap/demos/lap/index.html#panel=library&view=duplicates):** it opens **Library** with the **Duplicates** pane. The sample photos include two duplicate pairs: change which copy is marked **Keep** and clean them up (nothing is really deleted). On the **Similar Images** tab, click **Analyze similar images**.

Lap finds two kinds of doubles: **duplicates** are exactly the same files, even with a different name or in a different folder; **similar images** look alike, such as a burst of photos taken in quick succession.

Lap always searches the current view. Open **Library → All files** to check your whole library, or a single album, folder or collection to check only that part. If you have files selected, only the selection is checked. Files that are only stored online in the cloud are skipped; the number is shown in the results.

### Setting keep rules

With **Keep rules** you decide in advance which copy Lap automatically marks as **Keep**. You open them in the duplicates panel. The rules apply in all Lap windows and are applied in this **Priority order**:

| Rule | Choices |
| --- | --- |
| **Preferred folders** | Click **Add folder** for folders where you want to keep the originals. Subfolders count too; folders higher in the list take precedence. Drag folders to change the order. |
| **Preferred format** (similar images only) | **RAW first**, **JPEG / HEIC first** or **Ignore** |
| **Preferred size** (similar images only) | **Highest resolution**, **Lowest resolution**, **Largest file size**, **Smallest file size** or **Ignore** |
| **Preferred date** | **Created earliest**, **Created latest**, **Modified earliest** or **Modified latest** |

The two halves of a RAW+JPEG pair are never treated as duplicates of each other.

### Cleaning up duplicates

1. Open the view and click **Duplicates** in the toolbar [🖥️](https://julyx10.github.io/lap/demos/lap/index.html#panel=library&view=duplicates).
2. Stay on the **Duplicates** tab and wait for the scan to finish. You'll see the duplicate sets and how much space is **Reclaimable**.
3. Click a set. In each set, one file is marked **Keep** (the lock icon), according to your keep rules.
4. Prefer a different copy? Click the lock next to that file. **Compare** shows the copies side by side.
5. Clean up: **Delete Selected** deletes the selected copies in this set; **Move all to trash** does this for every copy not marked *Keep*, in all sets at once.

The files go to your computer's trash, so you can still restore them. If you chose permanent deletion under **Settings → Advanced**, the button is called **Delete all** and the files do not go to the trash.

### Reviewing similar photos

1. Open the **Similar Images** tab and click **Analyze similar images**. Lap only analyzes when you ask it to. With many photos this can take a few minutes.
2. Go through the **Similar Sets**. Lap has already marked one photo as *Keep* according to your keep rules; change that with the lock if needed, select the rest and click **Delete Selected**.

How closely photos must match to end up in the same set is set under **Settings → Search → Similar images → Grouping strictness**. For picking the best shots from a series, culling with **P** and **X** (chapter 4) is often faster.

## 7. Editing and external apps

### Quick edits in Lap

Lap has a simple editor for quick corrections; for heavier work, use your own photo editor.

1. Select one photo and press **Ctrl+E** (Mac: **⌘E**), or right-click → **Edit…**.
2. On the **General** tab you can **Crop** (free or with an aspect ratio), straighten with **Angle** (a ruler for any angle, which snaps back to 0° and can be fine-tuned with the arrow keys), **Rotate left** / **Rotate right**, **Flip horizontal** / **Flip vertical** and **Resize**.
3. On the **Adjust** tab, choose a preset (such as *Vivid*, *Warm* or *Black & White*) or set brightness, contrast, saturation, hue and blur yourself. **View original** compares with the original.
4. Click **Save** and choose **Overwrite original file** or **Save as a new file**, with a new name, format (JPEG, PNG or WEBP) and quality.

Overwriting can't be undone. If in doubt, save as a new file. **Rotate view** (**R** / **Shift+R**) only rotates the photo on screen, not the file itself.

### Opening in another program

1. Under **Settings → Advanced → External apps** [🖥️](https://julyx10.github.io/lap/demos/lap/index.html#settings=advanced), choose a program for **Open photo in** and **Open video in**. Use **Manage external apps** to add more and choose a default.
2. Select one or more files and press **Ctrl+Shift+E** (Mac: **⇧⌘E**), or right-click → **Open in external app…**.

Are the thumbnail or details not updated after you edited a file in another program? Right-click it and choose **Refresh file info**. This also works for several selected files at once.

If Lap reports that refreshing failed for some files, choose **Refresh file info** again; it usually works the second time.

### Saving metadata to XMP

Lap can write your favorites, ratings, culling marks, tags and the fields from **Edit metadata** (title, headline, description, creator, copyright) to an **XMP sidecar**: a small `.xmp` file next to the photo. Other photo programs that read XMP sidecars can then see this information too.

1. Select one or more files.
2. Right-click and choose **Save Metadata to XMP**.

Lap only changes its own data and leaves the rest of an existing sidecar untouched. The photo files themselves are not modified. When you rename, move, copy or delete a file in Lap, its sidecar goes along with it.

### Creating a collage

Turn a selection of photos into a single image to share or print.

1. Select at least two photos, right-click and choose **Create collage…**. The collage opens in its own window.
2. Under **Layout**, choose a style: **Card view**, **Tile view**, **Justified view** (mosaic), **Masonry view** or **Freeform** (a pile of photos, Picasa style). In a freeform collage you can drag, rotate, resize and bring photos to the front; **Random collage** shuffles the layout.
3. Under **Page**, set the **Size** (A4, 10 × 15 cm, **Screen 16:9** or **Square**) and the **Orientation**.
4. Under **Style**, choose the **Background**, **Spacing**, **Border** and optionally **Draw shadows** or **Random rotation**.
5. Click **Print** or **Save as**. Lap builds the collage at full resolution from the original photos.

Your settings are remembered for the next collage.

## 8. Library data and backups

Your photos and videos always remain ordinary files in their own folders. In addition, Lap keeps a **library**: a local database with everything Lap knows about your files.

| Stored in the photo file (or the XMP sidecar) | Stored in Lap's library |
| --- | --- |
| The photo or video itself | Favorites, ratings, picks and rejects |
| EXIF data: date taken, camera, lens, GPS, orientation | Tags, descriptions, titles and other metadata |
| Edits you **saved** in the editor | Collections and smart albums |
| Whatever you wrote with **Save Metadata to XMP** | Faces, search data and thumbnails |

### Metadata from other programs

On every scan and refresh, Lap reads the metadata already in your files (EXIF and IPTC) and in XMP sidecars next to them: favorites, ratings, tags, culling marks, GPS, date taken, title, headline, description, creator and copyright. If something is in both the file and the sidecar, the sidecar wins. Changes you made yourself in Lap are kept.

This is on by default. Turn it off under **Settings → Metadata → Import metadata → From EXIF, IPTC and XMP** [🖥️](https://julyx10.github.io/lap/demos/lap/index.html#settings=metadata).

This means:

- What you change in Lap is at first stored only in Lap's library. Other programs only see it after you use **Save Metadata to XMP** (chapter 7). Do this too if you take your photos to another computer.
- If you rename or move files **outside** Lap, Lap may not recognize them as the same files, and tags or ratings can be lost unless they are also in an XMP sidecar. So do this in Lap (chapter 4).
- Uninstalling Lap or clearing the library never deletes your photos.

### Making a backup

1. Open **Settings → Advanced** [🖥️](https://julyx10.github.io/lap/demos/lap/index.html#settings=advanced) and, under **Library data maintenance**, click **Backup**.
2. Choose the libraries and save the ZIP file, for example on your backup drive or NAS.

Restoring is done with **Restore** in the same place. Libraries with an existing name are renamed; existing data is not overwritten.

For extra safety: write your tags, ratings and descriptions to sidecars with **Save Metadata to XMP** (chapter 7). They are included in the regular backup of your photo folders and can be read without Lap.

### Changing the storage location

By default, Lap stores its library in your system's standard app data folder. To choose another location:

1. Under **Settings → Advanced**, click **Change** next to **Change data location**.
2. Choose a folder, preferably on a **local** drive for the best speed.

**Reset default location** reverts this. The location can't be changed while an album or faces are being indexed.

Lap moves the data safely: if some old files can't be removed, Lap tells you which ones, so you can clean them up yourself.

### Moving the thumbnail cache

Thumbnails can take up a lot of space. You can move them to another drive, separately from the library:

1. Under **Settings → Advanced → Thumbnail cache**, click the button next to **Change cache location** and choose a folder.
2. Click **Start**. Lap moves the thumbnails of all libraries; the new location is only used once that has succeeded. If you cancel, everything stays as it was.

If that drive is later not connected, Lap tells you. You can then carry on with **Continue and regenerate**: Lap recreates the thumbnails in the new location as needed, and your photos and library data stay unchanged. In the same place, **Change thumbnail resolution** lets you choose **Low (256 px)**, **Standard (512 px)** or **High (1024 px)**.

### Cleaning up unused thumbnails

After you delete or move photos, thumbnails that nothing uses any more are sometimes left behind. Since 0.4.1 you can clean them up for all libraries at once:

1. Open **Settings → Advanced → Thumbnail cache**.
2. Click **Clean** next to **Clean unused cache**.

Lap shows the progress per library and then reports how much space was freed. Your photos and library data stay unchanged.

### Multiple libraries

Extra libraries are useful for completely separate collections, such as *Family* and *Work*, each with its own albums, tags and settings. Click the library name at the top of the sidebar to switch, or choose **Manage libraries…** to add, rename, hide or delete them. Deleting a library erases its database (albums, tags, ratings), but never your photos.

**Manage libraries** shows how much space each library's thumbnail cache takes up. Since 0.4.1, cleanup is done under **Settings → Advanced → Thumbnail cache** (see above).

### External drives and NAS

- Mount the drive or network share first (on Windows with a drive letter, on macOS under `/Volumes`, on Linux usually under `/media` or `/mnt`) and then add the folder as an album.
- If the drive isn't connected, the album stays visible with a warning icon. You can keep browsing the stored thumbnails and details, including in **All files**. Actions that need the original file (such as editing and dragging out) are disabled until you reconnect the drive.
- Always use the same mount point or drive letter. Lap stores full paths and otherwise can't find the files.
- Scanning over the network is slower than locally, especially the first time.
- When you reconnect the drive, Lap picks the album up again automatically.

### Files in iCloud or OneDrive

Folders synced with iCloud Drive (macOS) or OneDrive (*Files On-Demand*) can be added as albums as usual. Files that are only stored online are included without being downloaded; they get the label **Available online only**. Lap never downloads them on its own. Actions that need the original file, such as opening at full size, editing and dragging out, only work once the file is on your computer: download it first in your cloud app (for example with *Always keep on this device*).

## 9. Troubleshooting and FAQ

These questions come from the [GitHub issues](https://github.com/julyx10/lap/issues) and from users.

### Photos and albums

**I added photos, but they don't show up.** Click **Refresh**, or right-click the album and choose **Scan album**. For a new subfolder: right-click the parent folder → **Refresh folders**. [See chapter 2](#2-adding-photos-later).

**Do I need to create a new album for new photos every time?** No, only for photos in a completely new location. [See chapter 2](#2-adding-photos-later) for the other ways.

**I can't add a folder as an album.** Albums can't overlap. Browse the folder inside the album it already belongs to.

**A folder shows no files, but it has subfolders with photos.** Turn on **Show files from subfolders** in the **⋯** menu at the top of **Albums** in the sidebar.

**Files I renamed or deleted outside Lap (in my file manager) still appear in Lap.** Choose **Refresh folders** on the parent folder, or **Scan album**. Avoid this by doing it in Lap.

**The scan was interrupted.** Choose **Continue** on the next launch. If one file keeps getting stuck, choose **Skip this file and continue**.

**My album on an external drive or NAS isn't reachable.** You can keep browsing the stored thumbnails. For editing, dragging and other actions on the original, reconnect the drive with the same drive letter or mount point. [See chapter 8](#external-drives-and-nas).

**An album shows as missing, but the photos are still there.** Check that the drive is connected with the same drive letter or mount point. If the folder was moved or renamed, you can't relink the album yet: remove the album and add the folder again. Tags, ratings and descriptions that were only stored in Lap may be lost. So write them out regularly with **Save Metadata to XMP**: when you add the folder again, Lap reads them back in.

**Can I use photos that are only stored online in iCloud or OneDrive?** Yes. Since 0.4.0, Lap shows them with the label **Available online only**, without downloading them. To open, edit or drag them, download them in your cloud app first. When finding duplicates, Lap skips them. [See chapter 8](#files-in-icloud-or-onedrive).

**Can I run Lap from a USB stick on different computers?** Not yet. Lap stores full paths, so a library doesn't move along to another computer or drive letter.

**Dates are shown in a different format than I expect.** By default, Lap follows your computer's region settings. Since 0.4.0, on Windows Lap also follows your own custom date format from the region settings. Choose **Follow app language** under **Settings → General → Date & time format** if you want the format of the selected language.

**Can I fill in city, state and country as IPTC?** No. **Locations** in the sidebar comes from the GPS in the photo, not from IPTC fields such as city or country. You cannot fill in those fields in Lap.

**My RAW photos look darker or different than on the camera.** Choose a different **Default preview source** under **Settings → RAW**: the **Embedded Preview** looks most like the camera, **Auto Brighten** brightens a rendered RAW. In the viewer, switch per photo with the RAW label or **Alt+R** (Mac: **⌥R**).

**Cropping or editing a photo fails.** Often the file's content doesn't match its extension, for example a PNG saved as `.jpg`. Update to 0.4.1: Lap then recognizes the real format.

**I only want to throw away the JPEG of a RAW pair.** Press **Delete** and choose **JPEG / HEIC only**. [See chapter 4](#renaming-moving-and-deleting-files).

**How do I see the RAW and JPEG of the same photo as one item?** Turn on **Settings → RAW → Group RAW Pairs**. [See chapter 3](#raw-photos).

**Shortcuts do nothing, or something else, on my AZERTY keyboard.** Update to 0.4.0: shortcuts now follow the letter on the key. Note that a few shortcuts have changed, such as **Ctrl+E** for editing and **Z** for zooming (see the table in chapter 3).

### Search and people

**Searching in my own language gives odd results or none at all.** The default model only understands English. Choose **Multilingual** under **Settings → Search → Choose model** and restart Lap.

**Downloading the multilingual model fails.** Start the download again; since 0.4.0 it resumes where it left off, even after restarting Lap.

**I don't see People in the sidebar.** Face recognition is off by default. Turn it on under **Settings → Search → People search**, then choose **Index faces**.

**Searching by description doesn't find my newest photos.** Wait until the scan has finished *Preparing search*.

### Tags and data

**Other programs don't see my tags and ratings.** They are stored in Lap's library. Select the photos and choose right-click → **Save Metadata to XMP**. [See chapter 7](#saving-metadata-to-xmp).

**My tags and ratings from another program don't appear in Lap.** Check that **Settings → Metadata → From EXIF, IPTC and XMP** is on and choose **Scan album**. After updating to 0.4.0, Lap re-reads all files once; with a large library this can take a while.

**Can Lap tag photos automatically?** No, Lap doesn't create tags by itself. You can still find untagged photos with **Subjects**, **People** and searching by description. [See chapter 5](#5-search-and-people).

**Where did my tag groups go?** Since 0.4.0, tags are arranged in a tree with child tags. [See chapter 4](#tags).

**Where did the comment (C) go?** It is now called **Description**: right-click → **Description…**, or **M** for **Edit metadata**.

**Can I use a metadata template for creator and copyright?** No. Select the photos and press **M**. Only the fields you fill in are changed. You cannot edit **Credit**, **Source**, **Usage terms** or **Copyright URL** in Lap. [See chapter 4](#description-title-and-other-metadata).

**Where did "Clean unused cache" go?** Since 0.4.1 it is no longer in **Manage libraries**, but under **Settings → Advanced → Thumbnail cache**. [See chapter 8](#cleaning-up-unused-thumbnails).

**I chose a custom storage location, but the old folder still exists.** Since version 0.3.3, Lap tells you after moving which old files couldn't be removed. First check that Lap works properly with the new location and make a backup. Only then delete the old files it listed, with Lap closed.

### Installation

**How do I change Lap's language?** Since 0.4.0, Lap starts in your computer's language the first time. Otherwise: **Settings → General → Language & region → Select language**.

**Windows SmartScreen blocks the installation.** The Windows installer isn't signed yet. Choose **More info → Run anyway**, or **Keep anyway** if your browser blocks the download.

**Windows puts a shortcut on the desktop after every update.** This is a known limitation of the installer; just delete the shortcut.

**How do I update the AppImage version?** Download the new AppImage from the [releases page](https://github.com/julyx10/lap/releases/latest) instead of using the built-in updater. If you use AppImageUpdate or AppImageLauncher, you can also download just the changes with those.

**Videos don't play on Linux.** Install the GStreamer plugins: `sudo apt install gstreamer1.0-libav gstreamer1.0-plugins-good`.

**Lap quits when I open a video (macOS).** This happened in 0.4.0 when opening a video or switching between videos with the arrow keys, especially in folders with both photos and videos. Update to 0.4.1. If Lap then says *Original photos and videos could not be loaded*, restart Lap.

**Lap's window is transparent (Linux).** Update to 0.4.1. The window is solid again there, and on first launch it has the same size as on Windows and macOS.

**A video format isn't supported.** Set up an external player under **Settings → Advanced → External apps** and open the video with **Ctrl+Shift+E** (Mac: **⇧⌘E**).

### Still stuck?

Search the [existing issues](https://github.com/julyx10/lap/issues) or ask in [Lap Q&A](https://github.com/julyx10/lap/discussions). Mention your operating system, your Lap version (**Settings → About** [🖥️](https://julyx10.github.io/lap/demos/lap/index.html#settings=about)) and the steps to reproduce the problem.

---

## License

© 2026 Mc5. This guide is licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). You may share and adapt it, even commercially, as long as you credit Mc5 as the author, link to this license and indicate whether you made changes.

Lap itself is a project by [julyx10](https://github.com/julyx10/lap) and has its own license (GPL-3.0-or-later).
