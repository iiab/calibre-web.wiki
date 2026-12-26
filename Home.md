# Calibre-Web

_Build your own "YouTube/Vimeo[*] Learning Library" using Internet-in-a-Box!_

[*] We aim to help educators download the videos and audio recordings they truly need, from [almost 2000 websites](https://github.com/yt-dlp/yt-dlp/blob/master/supportedsites.md).

[Calibre-Web](https://github.com/iiab/iiab/blob/master/roles/calibre-web/README.rst#calibre-web-readme) (initial release 2015) is an exceptional tool based on [Calibre](https://calibre-ebook.com/) (initial release 2006) for organizing, converting, reading and listening to e-books.  Starting in 2023/2024, this is being modified for [Internet-in-a-Box (IIAB)](https://internet-in-a-box.org/) to not only allow you to collect and organize digital books — but also the learning videos, audiocasts and images most needed by your community or family — all thanks to Calibre-Web's familiar and intuitive interface!

<!-- This wiki is designed to guide you through the new features we added and help you get the most out of this enhanced version. You'll find detailed instructions on how to install and use the new features, how to configure them to suit your preferences, and answers to frequently asked questions. -->

1. [About](#about)
   1. [E-books and Audiobooks](#e-books-and-audiobooks)
   2. [Videos and Images](#videos-and-images)
   3. [Don't judge a book by its Cover!](#dont-judge-a-book-by-its-cover)
   4. [Comments and Thumbs Up/Down](#comments-and-thumbs-updown)
   5. [Custom Properties](#custom-properties)
   6. [Themes](#themes)
2. [What's New in 2025 and 2026](#whats-new-in-2025-and-2026)
3. [Download Online Media](#download-online-media)
   1. [Setting the Maximum Number of Videos to Download](#setting-the-maximum-number-of-videos-to-download)
   2. [Tweaking Video Quality](#tweaking-video-quality)
   3. [Warning about overweight videos!](#warning-about-overweight-videos)
4. [Backend](#gear-backend)
   1. [xklb and yt-dlp Installation](#xklb-and-yt-dlp-installation)
   2. [Integration of xklb in Calibre-Web](#integration-of-xklb-in-calibre-web)
   3. [Key Components of editbooks.py and download.py](#key-components-of-editbookspy-and-downloadpy)
   4. [Searching captions and subtitles](#searching-captions-and-subtitles)
   5. [[TODO] Supporting redownloading videos with the same ID](#todo-supporting-redownloading-videos-with-the-same-id)
   6. [Testing](#testing)
5. [Installation](#wrench-installation)
   1. [Upgrading](#upgrading)
   2. [How do I test a pull request (PR) ?](#how-do-i-test-a-pull-request-pr-)
   3. [Can I transplant an old Calibre-Web and its content, to a new IIAB?](#can-i-transplant-an-old-calibre-web-and-its-content-to-a-new-iiab)
6. [Troubleshooting](#troubleshooting)
   1. [How do I check logs?](#how-do-i-check-logs)
   2. [What /tmp folders are used?](#what-tmp-folders-are-used)
   3. [Known Issues](#known-issues)


## About

### E-books and Audiobooks

Calibre-Web's longstanding support for E-books and audiobooks is what makes it great!

Administrators can fine-tune which such file formats are allowed after logging in to Calibre-Web, under **Admin > Edit Basic Configuration > Feature Configuration** — by adding or removing file formats in the **Allowed Upload Fileformats** section.

🍒 GURU TIP 🍒

The **Enable Uploads** checkbox should already be set, and the Admin account (e.g. teachers!) can already upload and download.  But feel free to also enable uploads/downloads on a per-user basis (using each user's **Allow Uploads** checkbox) e.g. if a student co-librarian is helping everyone manage the collection?  (N.B. The **Enable Uploads** checkbox might be renamed to **Enable adding content** in future.)

When an administrator adds a new user, all permissions except **Admin User** are preselected, including **Allow Uploads**, **Allow Edit** and **Allow Delete Books**.  So for students, uncheck the permissions they should not have!


### Videos and Images

Internet-in-a-Box is extending Calibre-Web's E-book and audio capabilities — by adding support for common video and image formats.

The aim is to help you organize the most meaningful learning videos, illustrations and photos — rather than just traditional books.  <!-- the file formats traditionally associated with... manage their media, ensuring a smooth reading experience directly in their browser. -->

Below is a list of the media formats (see [EXTENSIONS_AUDIO, EXTENSIONS_VIDEO, EXTENSIONS_IMAGE](https://github.com/iiab/calibre-web/blob/79c0388710e3eb51ca466e105c83ea4352615e85/cps/constants.py#L166-L170)) we've been working on to ensure full support, including upload, playback and display of associated [covers a.k.a. thumbnails a.k.a. posters](https://github.com/iiab/calibre-web/wiki#dont-judge-a-book-by-its-cover).  These results come from uploading one small file of each format on Ubuntu 26.04 on 2026-12-25, and checking what the server sent back.  Whether a file then plays or displays also depends on the browser.

**Video formats:**

| Video format | Upload | Playback ("Watch in Browser") | Cover
|--------------|--------|----------|------
MP4 | Supported | Supported | Made from a video frame
WEBM | Supported | Supported | Made from a video frame
MKV | Refused on Ubuntu 26.04 — see [PR #407](https://github.com/iiab/calibre-web/pull/407) | Not tested | Not tested

As of Q4 2023, rarely used video formats (e.g. MKV, AVI... ?) were increasingly being [removed from browsers](https://phoronix.com/news/Mozilla-Eyes-Dropping-Theora).  We too try to follow these norms.  Design will evolve per community needs — see discussion on ["Remove unsupported formats" (PR #16)](https://github.com/iiab/calibre-web/pull/16).

_In short for video, we strongly recommend MP4 or WebM in most all cases, as these can be played without hassle in most browsers._

**Image formats:**

| Image format | Upload | Display ("View in Browser") | Cover
|--------------|--------|----------|------
JPG, JPEG | Supported | Supported | The image itself
PNG | Supported | Supported | The image itself
GIF | Supported | Supported | The image itself
WEBP | Supported | Supported | The image itself
[SVG](https://github.com/openzim/python-scraperlib/issues/113) | Supported | Supported | Not verified (the SVG is sent to browsers labeled as a JPEG)

**Audio Formats:**

[Provide link/context for audiobook/podcast/music browser norms, mentioning those [removing {ogg,wav} support for MP3](https://github.com/canonical/lxd/pull/12383) ?]

| Audio format | Upload | Playback ("Listen in Browser") | Cover
|--------------|--------|----------|------
MP3, OGG, OPUS, WAV, FLAC, M4A | Supported | Supported | Generic cover, for test files without embedded cover art
M4B | Accepted by default, not tested | Not tested | Not tested

**E-book Formats:**

[Provide link/context around modern & evolving norms!]

- Accepted by default: AZW, AZW3, CB7, CBR, CBT, CBZ, DJV, DJVU, DOC, DOCX, EPUB, FB2, HTML, KEPUB, LIT, MOBI, ODT, PDF, PRC, RTF, TXT
- Of these, Calibre-Web has a built-in reader ("Read in Browser") for: CBR, CBT, CBZ, DJV, DJVU, EPUB, KEPUB, PDF, TXT

**Maximum upload size:** 10,000 MB per upload.  Hover over the **Upload** button to see this limit.


### Don't judge a book by its Cover!

Major websites like YouTube and Vimeo typically offer static image cover art to showcase each video/song/podcast/etc.  In other cases, we will try to auto-extract cover art (a.k.a. thumbnail, a.k.a. poster) from the beginning of videos, using [FFmpeg](https://ffmpeg.org/).

Whereas for illustrations, maps and photos, the image itself can automatically be turned into cover art.

We crop rectangular cover art so that it fits into a square ([PR #80](https://github.com/iiab/calibre-web/pull/80)) allowing users to browse video/book titles, similar to the squares appearing in Google Photos' mobile app.  CLARIFICATION: We avoid [letter-boxing](https://en.wikipedia.org/wiki/Letterboxing_(filming)), as that "archivist's approach" shrinks cover art too much.

How is cover art chosen?

**Videos from the "Download to IIAB" button:** If a matching cover is found in the video file's directory, it is set as the cover.  (It must be a `.webp`, `.jpg`, `.png` or `.gif` with the same file name as the video.  yt-dlp puts it there, if the website offers a thumbnail.)  If there is none, FFmpeg takes a frame from the video ([source code](https://github.com/iiab/calibre-web/blob/79c0388710e3eb51ca466e105c83ea4352615e85/cps/uploader.py#L297-L313)).

**Uploaded videos:** FFmpeg takes a frame from the video ([source code](https://github.com/iiab/calibre-web/blob/79c0388710e3eb51ca466e105c83ea4352615e85/cps/uploader.py#L349-L373)).

**Uploaded images:** the image itself becomes the cover.

If FFmpeg fails: a downloaded video gets Calibre-Web's generic cover, and an uploaded video gets no cover.  According to [PR #410](https://github.com/iiab/calibre-web/pull/410), uploaded videos get no cover on Ubuntu 27.04, because Calibre-Web uses an option that FFmpeg 9 removed.

CAUTION: Calibre-Web sneakily renames each .webp cover file (originating from yt-dlp) to cover.jpg (https://github.com/iiab/calibre-web/blob/79c0388710e3eb51ca466e105c83ea4352615e85/cps/editbooks.py#L1182-L1193), even despite graphic internals remaining WebP!  This is very sloppy, but as of May 2024 we're going to continue to live with this (respecting Calibre-Web's awkward-but-still-functional upstream decision).  2026-12-25 UPDATE: This is still true, and it also applies to uploaded PNG, GIF, SVG and WebP images.  PR #410 (not yet merged) proposes storing small JPEGs instead.


### Comments and Thumbs Up/Down

Every book, video, audio file and image has a **Rating & Comments** section at the bottom of its details page (since February 2026: [PR #349](https://github.com/iiab/calibre-web/pull/349), [PR #359](https://github.com/iiab/calibre-web/pull/359)):

- Anyone who can open the page can read the comments, including **Guest**.
- Posting a comment or clicking thumbs up/down requires logging in.
- Each user sees only their own thumbs up/down.  The page does not show totals.
- The web page has no button to edit or delete a comment.
- Comments and thumbs are stored in `/library/calibre-web/config/app.db`, so include that file in your backups.


### Custom Properties

Custom properties are extra metadata fields that you define for your own library, such as participants, location or production notes (since July 2026: [PR #369](https://github.com/iiab/calibre-web/pull/369)).  They are [Calibre custom columns](https://manual.calibre-ebook.com/custcol.html), and appear when editing metadata, on details pages and in **Advanced Search**.  They can also be shown in the left sidebar.

An administrator creates them under **Admin > Manage Custom Properties**.  Creating one requires Calibre's `calibredb` program, which IIAB does not install by default (`calibre_install: False`).

**WARNING: As of 2026-12-25, the "Manage Custom Properties" page fails with "500 Internal Server Error",** because its template was left behind when upstream moved Calibre-Web's page templates into theme folders.  [PR #387](https://github.com/iiab/calibre-web/pull/387) (not yet merged) adds the page to both themes.


### Themes

Please keep the **Standard Theme**, which is IIAB's default (**Admin > Edit UI Configuration > Theme**).

As of 2026-12-25, the **caliBlur! Dark Theme** lacks these IIAB features: the **Download to IIAB** button, the **Watch in Browser** button for videos, the **View in Browser** button for images, and the **Rating & Comments** section.


## What's New in 2025 and 2026

Upstream changes from [janeczku/calibre-web](https://github.com/janeczku/calibre-web) are also merged regularly, most recently on 2026-12-13 ([PR #401](https://github.com/iiab/calibre-web/pull/401)).  These are the main changes specific to IIAB Calibre-Web:

**For teachers and students:**

| When | What changed | Details
|------|--------------|--------
Dec 2026 | Playing, downloading and uploading large files no longer loads the whole file into memory.  This fixes the "502 Bad Gateway" crashes on computers with little RAM. | [PR #388](https://github.com/iiab/calibre-web/pull/388), [#79](https://github.com/iiab/calibre-web/issues/79)
Dec 2026 | Languages missing from Calibre's translations can be chosen for books and videos, using their English ISO 639-3 names (e.g. Cineni, Dghwede). | [PR #400](https://github.com/iiab/calibre-web/pull/400)
Dec 2026 | PDFs open in older browsers again. | [PR #395](https://github.com/iiab/calibre-web/pull/395)
Jul 2026 | Custom properties.  _See the [WARNING](#custom-properties) above._ | [PR #369](https://github.com/iiab/calibre-web/pull/369)
Feb 2026 | [Comments and thumbs up/down](#comments-and-thumbs-updown). | [PR #349](https://github.com/iiab/calibre-web/pull/349), [PR #359](https://github.com/iiab/calibre-web/pull/359)
Jul 2025 | Videos with `&` in their title play again. | [PR #322](https://github.com/iiab/calibre-web/pull/322)

**For IIAB operators:**

| When | What changed | Details
|------|--------------|--------
Dec 2026 | Calibre-Web runs `lb-wrapper` from its own `scripts` folder, with `lb` and `yt-dlp` from its own Python virtual environment instead of pipx.  IIAB also installs [Deno](https://deno.com/) there, for YouTube downloads. | [PR #402](https://github.com/iiab/calibre-web/pull/402), [PR #406](https://github.com/iiab/calibre-web/pull/406), [iiab/iiab PR #4625](https://github.com/iiab/iiab/pull/4625)
Dec 2026 | The Python virtual environment moved to `/usr/local/calibre-web-py3/.venv` | [PR #396](https://github.com/iiab/calibre-web/pull/396), [iiab/iiab PR #4601](https://github.com/iiab/iiab/pull/4601)
Dec 2026 | Uses version 4 of xklb (now called "library"), which renamed many of its commands. | [PR #385](https://github.com/iiab/calibre-web/pull/385)
Dec 2026 | Each downloaded video is added to the library by its own background task. | [PR #405](https://github.com/iiab/calibre-web/pull/405)
Sep-Oct 2026 | Clearer handling of failed downloads, and of older `xklb-metadata.db` files. | [PR #383](https://github.com/iiab/calibre-web/pull/383), [PR #384](https://github.com/iiab/calibre-web/pull/384)
Jun 2026 | Calibre-Web's own **Check for Update** button is gone, as it could break an IIAB install ([#31](https://github.com/iiab/calibre-web/issues/31)).  Use [iiab-update](#upgrading) instead. | [PR #375](https://github.com/iiab/calibre-web/pull/375)
Oct 2025 | yt-dlp [updates itself](#how-yt-dlp-stays-up-to-date) when you download videos. | [PR #339](https://github.com/iiab/calibre-web/pull/339)
May-Jul 2025 | Downloads work again with recent Python 3 versions (3.12+). | [PR #312](https://github.com/iiab/calibre-web/pull/312), [PR #323](https://github.com/iiab/calibre-web/pull/323)

**For developers:** automated tests run on every push and pull request.  See [Testing](#testing).


## Download Online Media

We support downloading from popular video platforms like YouTube.  For YouTube, our support extends to a wide range of URLs:

- Standard video URLs (e.g., https://www.youtube.com/watch?v=KFVdHDMcepw)
- Short URLs (e.g., "youtu.be/KFVdHDMcepw")
- Playlists URLs (e.g., https://www.youtube.com/playlist?list=PLJicmE8fK0EiFngx7wBddZDzxogj-shyW)
- Individual video URLs from playlists (e.g., https://www.youtube.com/watch?v=KFVdHDMcepw&list=PLJicmE8fK0EiFngx7wBddZDzxogj-shyW&pp=iAQB)
- Playlists of playlists (e.g., https://www.youtube.com/@TEDEd/playlists)
- Channel URLs (e.g., https://www.youtube.com/@TEDEd)

For Vimeo, support is experimental.  On 2026-12-25, the two public Vimeo videos we tried both failed, with yt-dlp reporting: "The web client only works when logged-in."  See also [#78](https://github.com/iiab/calibre-web/issues/78) and [#171](https://github.com/iiab/calibre-web/issues/171).

After you log into Calibre-Web (at http://box/books), a **Download to IIAB** button is displayed near the top of the page (if your Calibre-Web user's role allows for it, i.e. **Allow Uploads**, and you're using the [Standard Theme](#themes)).  This works a bit like the command-line tool [calibredb](https://manual.calibre-ebook.com/generated/en/calibredb.html) but in a friendlier way, allowing you to directly import the educational videos (and their metadata) that your students need.

If after clicking **Download to IIAB** you specify the URL for a YouTube channel or playlist or similar, a public Calibre-Web bookshelf will be auto-created to store them.  If the bookshelf name is already taken, a numbered suffix will be added to create a unique bookshelf name, e.g. "My Playlist (2)".  Finally, a suitable subset of the channel or playlist's videos (up to 100 videos) will be added to the bookshelf, one at a time, over ensuing minutes (or hours if necessary!)

Good to know:

- If the URL contains `&`, everything after the first `&` is ignored.  So `https://www.youtube.com/watch?v=VIDEO&list=PLAYLIST` downloads that one video, not the playlist.
- YouTube Shorts listed in a channel or playlist are skipped.  You can still download a Short using its own URL.
- Downloading the same URL again adds a [second copy](#todo-supporting-redownloading-videos-with-the-same-id) to your library.

Important metadata associated with every downloaded video is retained automatically, for teachers/students and all: title, author (e.g. the YouTube channel), publisher (e.g. "Youtube"), publication date, and the video's description followed by its original URL.  (If neither a description nor captions were found, both the description and the URL are left out.)  The language is not filled in — [PR #414](https://github.com/iiab/calibre-web/pull/414) (not yet merged) proposes this.

<!-- The challenge is not so much downloading of video(s) themselves, but rather how to store associated metadata in (or alongside) Calibre-Web's metadata.db database.  At first glance, the [xklb](https://github.com/chapmanjacobd/library/) command-line application seems a great candidate to enable ETL-like integration / translation as follows: -->

The [xklb](https://github.com/chapmanjacobd/library/) command-line application (now called "library", see its [usage](https://github.com/chapmanjacobd/library#usage), explained further below) enables ETL-like integration / translation — building on xklb's [database add video](https://github.com/chapmanjacobd/library#database-add-video) (formerly "tubeadd") and [download](https://github.com/chapmanjacobd/library#download) features to import useful video/playlist/channel metadata.

<!-- - Copy tables between xklb and Calibre-Web databases: simply define an interface to convert xklb tables to Calibre-Web tables.
Update or supplement `/library/calibre-web/metadata.db` with critical missing table(s) / field(s) like duration, size, views... -->

<!-- There is also this enhanced functionality added for managing online media by automatically creating bookshelves when the URL denotes a collection, such as a YouTube channel or playlist. Additionally, if the collection name is not unique, a numbered suffix is added to distinguish between multiple collections.

After the bookshelf is created, downloaded videos are dynamically added to it. This feature ensures that your educational content remains categorized and relevant without the need for too much manual intervention. -->


### Setting the Maximum Number of Videos to Download

When you submit a playlist URL containing more than 100 videos, Calibre-Web automatically sorts these videos in the background based on their views per day, leveraging metadata stored in the xklb-metadata.db database.  Following this sorting process, Calibre-Web proceeds to download the top 100 videos from the playlist and organizes them into a bookshelf named after the playlist title as explained in the [previous section](#download-online-media).  Channels work the same way.

Even if a playlist contains 100 or fewer videos, Calibre-Web still performs sorting based on views per day.  This ensures that the most relevant and popular content is prioritized for download.

Two consequences:

- The bookshelf's order is by views per day, not the playlist's original order.  [PR #409](https://github.com/iiab/calibre-web/pull/409) (not yet merged) proposes keeping the original order, for playlists of up to 100 videos.
- Metadata is fetched for the entire playlist or channel (except Shorts), one video at a time, before any download begins.  So very large channels or playlists take a long time, even though only 100 videos are downloaded ([#189](https://github.com/iiab/calibre-web/issues/189)).

To tailor this behavior according to your specific needs, such as accommodating playlists with more or less videos, you can customize the maximum number of videos to download by following the steps below:

1. After installing Calibre-Web, locate the file `constants.py` in the installation directory.  Typically, this file is located at `/usr/local/calibre-web-py3/cps/constants.py`.

2. Open `constants.py` in a text editor of your choice (as root).

3. In `constants.py`, find the line that defines `MAX_VIDEOS_PER_DOWNLOAD`.  This should be around line 52.

4. Modify the value assigned to `MAX_VIDEOS_PER_DOWNLOAD` according to your preference.  The default value is 100.  Change it to your desired maximum number of videos to download.

5. Save the changes to `constants.py`.

6. Restart the Calibre-Web service to apply the changes, by running: `sudo systemctl restart calibre-web`

By following these steps, you can customize the maximum number of videos that Calibre-Web will download when using the **Download to IIAB** button.

**WARNING: `iiab-update -f` refuses to upgrade Calibre-Web while this file is modified.**  So undo your change before upgrading, and make it again afterwards:

```
cd /usr/local/calibre-web-py3
sudo git checkout -- cps/constants.py
```


### Tweaking Video Quality

Which video/audio compression should be chosen?  [Low-income educators](https://github.com/iiab/calibre-web/issues/58#issuecomment-1841292811) can no longer be ignored, in every country.  So our 3 goals are:

1. Avoid **Bloated Media Files** that ["sabotage"](#warning-about-overweight-videos) SD cards, drives, Wi-Fi bandwidth, personal devices AND civic action (interpersonal/family learning) in low-income communities.
2. **Vivid Learning Videos** with non-blurry whiteboards/blackboards, clear illustrations, and life-like nature/science visualizations.
3. For blind users especially, reasonably **Comfortable Audio Quality**.

Thanks to the discussion at [yt-dlp #5169](https://github.com/yt-dlp/yt-dlp/issues/5169), [/usr/local/calibre-web-py3/scripts/lb-wrapper](https://github.com/iiab/calibre-web/blob/master/scripts/lb-wrapper) is evolving (based on [PR #60](https://github.com/iiab/calibre-web/pull/60), [PR #62](https://github.com/iiab/calibre-web/pull/62) and [PR #63](https://github.com/iiab/calibre-web/pull/63)) towards a target (viewing) bitrate of 1000 kbit/s.  As of December 2026, it uses these yt-dlp options: `--format=best --format-sort=tbr~1000`

Aligning codecs is a moving target with no perfect solution (definitely an art more than a science, evolving year by year!)  If you happen to be a video/audio professional with concrete suggestions for low-income educators — we ask you to please [email](https://internet-in-a-box.org/contributing.html) or [post](https://github.com/iiab/iiab/discussions) — helping us to get this right for all countries!

<!-- It allows for flexibility by considering various formats but still prioritizes quality aspects like resolution and bitrate. -->

🍒 GURU TIPS 🍒

Please don't edit `lb-wrapper` itself, as `iiab-update -f` refuses to upgrade Calibre-Web while that file is modified.  Instead:

- To **add** yt-dlp options, set the environment variable `YT_DLP_EXTRA_OPTIONS`.  For example, to limit the download speed to 1 MiB/s, run:

  ```
  sudo -i
  mkdir -p /etc/systemd/system/calibre-web.service.d
  cat > /etc/systemd/system/calibre-web.service.d/yt-dlp.conf << 'EOT'
  [Service]
  Environment="YT_DLP_EXTRA_OPTIONS=--limit-rate=1M"
  EOT
  systemctl daemon-reload
  systemctl restart calibre-web
  ```

- To **change** the script (e.g. its `FORMAT_OPTIONS` line), copy it to another name in the same `scripts` folder, edit the copy, and set the environment variable `LB_WRAPPER` to the full path of your copy.  Make a new copy after each upgrade, so you don't miss improvements.

In the past, we've also considered yt-dlp options like:

`--prefer-free-formats`: Prefer video formats with free containers over non-free ones of same quality.  WARNING: MP4 patents expired around 2018 (after 20 years) so this flag is currently quite flawed, regardless of its original (debatable) merits.

`--format best`: Requests best available quality for both video and audio, which yt-dlp [defines](https://github.com/yt-dlp/yt-dlp/blob/master/README.md#sorting-formats) as `--format-sort lang,quality,res,fps,hdr:12,vcodec:vp9.2,channels,acodec,size,br,asr,proto,ext,hasaud,source,id` as of 2023-12-14.

`--format-sort 'res:720,tbr~2000'`: Using `--format-sort` allows you to change the criteria for being considered the "best" (WARNING: this behaves very differently, based on whether-or-not you ALSO include `--format best` !)  Either Way: This particular example would instruct yt-dlp to sort the available formats based on resolution primarily, and TBR bitrate secondarily.  Firstly, it prefers formats with a resolution similar to 720p: `res:720` prefers larger videos, but no larger than "720p" — and the smallest video if there are no videos less than "720p" (CLARIFICATION: `res:720` actually refers to the minimum dimension, e.g. allowing for vertical videos, that are 720 pixels wide instead of 720 pixels high).  Secondarily, this example then favors viewing TBR bitrates of approximately 2000 kbit/s (`tbr~2000`).

`--format 'bestvideo[height<=720]+bestaudio/best[height<=720]'`: To understand how this works, see [yt-dlp docs](https://github.com/yt-dlp/yt-dlp/blob/master/README.md#format-selection) and their [examples](https://github.com/yt-dlp/yt-dlp/blob/master/README.md#format-selection-examples).


### Warning about overweight videos!

Local community videos should be compressed BEFORE uploading them to IIAB!  Of course, impatient/naive educators or parents will nevertheless sometimes try to upload "overweight videos" (HD, Ultra HD, etc) directly from their phones to IIAB.

To help impatient/naive uploaders recover (after they unwittingly pollute IIAB's storage/drive, or worse jam up IIAB's Wi-Fi learning hotspot), Band-Aid workarounds like FFmpeg post-processing within IIAB might be considered in future.

Of course putting such videos on a diet is NOT easy on low-end IIAB Raspberry Pi CPU's (in low-income regions without steady electricity especially!)

**So: educating educators showing them how to _compress their own videos in advance_ (on their own phones, or even by sending their videos thru WhatsApp) is critical to keeping videos lightweight!** ✅

**Large files and little RAM:** Before December 2026, playing or downloading a large video could crash Calibre-Web on computers with little RAM, showing "502 Bad Gateway" ([#79](https://github.com/iiab/calibre-web/issues/79)).  [PR #388](https://github.com/iiab/calibre-web/pull/388) fixed this by sending files in small pieces.  In a 2026-12-25 test on Ubuntu 26.04, Calibre-Web used under 200 MB of RAM while serving a 1.5 GB video.

Large videos still take up storage and Wi-Fi bandwidth, so the advice above still applies!


## :gear: Backend

### xklb and yt-dlp Installation

IIAB Calibre-Web installs [xklb](https://github.com/chapmanjacobd/library) (a.k.a. "library"), which also installs [yt-dlp](https://github.com/yt-dlp/yt-dlp).

This integration of **xklb** and **yt-dlp** provides a robust backend solution for downloading and organizing learning video downloads:

- **Online Video Download Support:** Described in [#7](https://github.com/iiab/calibre-web/issues/7), and implemented by [PR #6](https://github.com/iiab/calibre-web/pull/6).
- **Download Tasks Tracking:** Described in [#8](https://github.com/iiab/calibre-web/issues/8) and [#9](https://github.com/iiab/calibre-web/issues/9), implemented by [PR #10](https://github.com/iiab/calibre-web/pull/10), and improved with [PR #18](https://github.com/iiab/calibre-web/pull/18).
- **Automated Bookshelves:** Described in [#11](https://github.com/iiab/calibre-web/issues/11) (closed 2024-06-21).
- Searching thru video subtitles/captions/transcripts/lyrics — possible on the command line, but not yet in Calibre-Web itself: see [Searching captions and subtitles](#searching-captions-and-subtitles)

<!-- Support online video download: [PR deldesir/calibre-web-old#28](https://github.com/deldesir/calibre-web-old/pull/27) -->
<!-- **Fixes for URL Validation and Author Name:** Resolved in [PR deldesir/calibre-web-old#28](https://github.com/deldesir/calibre-web-old/pull/28) -->

These 3 command-line programs are used:

- `lb` is the command provided by xklb ("library").  It keeps track of videos and their metadata.  Many file names and log messages still say "xklb".
- `yt-dlp` does the actual downloading.
- `deno` ([Deno](https://deno.com/)) is a JavaScript runtime, which yt-dlp [needs for YouTube](https://github.com/yt-dlp/yt-dlp/wiki/EJS).  IIAB installs it on 64-bit computers (amd64 and arm64).  There is no Deno for 32-bit Raspberry Pi OS (armhf), so YouTube downloads may fail there.

IIAB also installs FFmpeg.  Downloading videos requires Python 3.12 or newer.

Since December 2026, all 3 programs are installed inside Calibre-Web's own Python virtual environment, instead of using pipx:

| Location | What it is
|----------|-----------
`/usr/local/calibre-web-py3` | Calibre-Web's source code (git)
`/usr/local/calibre-web-py3/.venv/bin` | `lb`, `yt-dlp`, `deno`, and the Python that runs Calibre-Web
`/usr/local/bin` | Links to `lb`, `yt-dlp` and `deno`, so you can run them from any folder
`/usr/local/calibre-web-py3/scripts/lb-wrapper` | Script that Calibre-Web uses to run `lb`
`/usr/local/calibre-web-py3/scripts/yt-dlp-updater` | Script that updates yt-dlp

If your IIAB was installed earlier, [iiab-update](#upgrading) makes these changes for you.  It also removes pipx's copies of library and xklb, and renames the old `/usr/local/bin/lb-wrapper` to `lb-wrapper.bak`.


#### How yt-dlp stays up to date

Websites like YouTube change often, so yt-dlp needs frequent updates.  Calibre-Web handles this automatically: when you use **Download to IIAB**, it first updates yt-dlp to the latest ["nightly" release](https://github.com/yt-dlp/yt-dlp-nightly-builds/releases), if the last update was more than 36 hours ago.  If the update fails (e.g. no Internet), it tries again during the first download at least 1 hour later.  Results are logged in `/var/log/xklb.log`

FYI yt-dlp offers [2 other release channels (nightly, master)](https://github.com/yt-dlp/yt-dlp#update-channels) if you need the bleeding edge!  As explained above, Calibre-Web already uses "nightly".

To update yt-dlp right now:

```bash
sudo rm -f /usr/local/calibre-web-py3/scripts/stamp-yt-dlp-update.timer
sudo /usr/local/calibre-web-py3/scripts/yt-dlp-updater
```

🍒 GURU TIPS 🍒

To check versions:

```bash
lb --version
yt-dlp --version
deno --version
```

For a quick test of xklb functionality: (this fetches a video's metadata, without downloading the video)

```bash
lb database add video test.db https://youtu.be/6GI0zANA3S4
```

To upgrade xklb ("library") to its latest version: (`iiab-update` also does this)

```bash
cd /usr/local/calibre-web-py3
sudo .venv/bin/pip install --upgrade -c requirements.txt library
```

To revert to a prior version, e.g. 4.3.6: (the next `iiab-update` will upgrade it again)

```bash
cd /usr/local/calibre-web-py3
sudo .venv/bin/pip install -c requirements.txt library==4.3.6
```


### Integration of xklb in Calibre-Web

**xklb** (a.k.a. "library") is integrated (as an external subprocess) into Calibre-Web, enabling the creation of an additional database (`/library/calibre-web/xklb-metadata.db`) to store additional metadata that Calibre-Web was not originally designed for — e.g. captions/subtitles/transcripts/lyrics.  <!-- media information in metadata fields or indices. This integration facilitates the management of media content within Calibre-Web by gathering data and organizing it effectively for easy access and retrieval. -->

**UNRESOLVED: Will audiobooks sometimes violate the assumption that all transcripts are stored on the xklb side (xklb-metadata.db) ?  If so, where exactly will these transcripts be stored on the Calibre-Web side (metadata.db ?) — and how will they be searchable?**

ASIDE: Two associated database files (`xklb-metadata.db-shm` for shared memory and `xklb-metadata.db-wal` for the write-ahead log) are temporary and [can generally be ignored](https://stackoverflow.com/questions/7778723/what-are-the-db-shm-and-db-wal-extensions-in-sqlite-databases).

#### 1. Creating a Database for Media Information

The integration process involves the automatic setup of `xklb-metadata.db` within Calibre-Web to store information related to the media content when a URL is provided via the _Download to IIAB_ button.  In the background, an external script (lb-wrapper) is run, ensuring the following command is run on behalf of the user, creating and updating the database:

```
lb database add video <database> <url> --force -vv
```

This database is designed to catalog metadata fields or indices that encompass essential details about the media, such as title, description, duration, and more.

#### 2. Updating the Database upon Download Requests

Upon receiving download requests for media files, lb-wrapper runs this command, which downloads the video, its thumbnail and its subtitles:

```
lb download --db <database> --video --include <url> --subs --write-thumbnail --live --live-from-start -o<outtmpl> --format=best --format-sort=tbr~1000 -vv
```

The integration enables automatic updating of the database.  This update process involves registering information about the downloaded media, including paths to the downloaded files.

#### 3. Information Extraction and File Management

Calibre-Web's own code then extracts specific information from the media (e.g. title, author and cover), adds it to Calibre-Web's `metadata.db`, and moves the files to the Calibre-Web library directory: `/library/calibre-web/`

Video downloads can be adjusted using these environment variables, in a systemd file [as shown above](#tweaking-video-quality):

| Variable | Default
|----------|--------
`YT_DLP_EXTRA_OPTIONS` | (none)
`LB_WRAPPER` | `/usr/local/calibre-web-py3/scripts/lb-wrapper`
`XKLB_DB_FILE` | `/library/calibre-web/xklb-metadata.db`
`XKLB_LOG_FILE` | `/var/log/xklb.log`
`TMP_DOWNLOADS_DIR` | `/library/downloads/calibre-web`

If you change `TMP_DOWNLOADS_DIR`, keep a folder named `calibre-web` in the path.  Otherwise downloaded videos lose their title and author.

_NB_ Here's a great way to see the actual content (e.g. schema and tables) of any .db (i.e. SQLite) file:

- Run as root: `apt install pipx`
- Run as root: `PIPX_HOME=/opt/pipx PIPX_BIN_DIR=/usr/local/bin pipx install datasette`
- Run as root: `datasette /library/calibre-web/xklb-metadata.db -h 0.0.0.0 -p 8080`
- Then browse to: http://box:8080 (anyone on your network can read that database, until you press &lt;CTRL-C&gt;)


### Key Components of editbooks.py and download.py

When a user initiates a download, a task is triggered calling xklb in the background.  This **Metadata Fetch** task is set up in [metadata_extract.py](https://github.com/iiab/calibre-web/blob/master/cps/tasks/metadata_extract.py) which is called from [editbooks.py](https://github.com/iiab/calibre-web/blob/master/cps/editbooks.py).  It then adds a **Download** task for each video, set up in [download.py](https://github.com/iiab/calibre-web/blob/master/cps/tasks/download.py).  Both are executed through a Python subprocess, using bash script: [/usr/local/calibre-web-py3/scripts/lb-wrapper](https://github.com/iiab/calibre-web/blob/master/scripts/lb-wrapper)


### Searching captions and subtitles

Calibre-Web's search box and **Advanced Search** do not search captions/subtitles, as of December 2026.  [PR #244](https://github.com/iiab/calibre-web/pull/244) attempted this but was closed without being merged.  The discussion continues in [#197](https://github.com/iiab/calibre-web/issues/197) and [PR #152](https://github.com/iiab/calibre-web/pull/152).

What works today:

- In **Advanced Search**, the **Description** field searches video descriptions.
- On the command line, you can search the captions that were downloaded.  For example, to search for "elephants":

  ```
  lb database search /library/calibre-web/xklb-metadata.db captions elephants
  ```

  Each result shows the matching text, its time in the video (in seconds), and the video's `media_id` number.


### [TODO] Supporting redownloading videos with the same ID

Currently our fork of Calibre-Web lets you download the same video again, but adds a second copy of it to your library, instead of updating the first one.  If you download the same playlist or channel again, you also get a second bookshelf, e.g. "My Playlist (2)".  (See the February 2024 discussion on [PR #125](https://github.com/iiab/calibre-web/pull/125).  Also, [PR #411](https://github.com/iiab/calibre-web/pull/411), not yet merged, proposes to skip videos that are already in the library.)

Here are some good reasons why we must work on properly supporting this:

1. **Dynamic Content**: Video content on platforms like YouTube can be subject to [change](https://support.google.com/youtube/topic/9257530) due to various reasons such as updates, edits, or revisions by the content creator or platform administrators. Users may want to ensure they have the most up-to-date version of the content.

2. **Metadata Updates**: Video metadata, including titles, descriptions, and tags, may be [altered](https://support.google.com/youtube/answer/57404) over time. Users may need to fetch the latest metadata associated with the video, ensuring that their local copies remain synchronized with changes made on the platform.

3. **Bookshelf Management**: Videos often belong to multiple bookshelves, and users may want to download or update these videos individually or as part of a bookshelf.

4. **Error Handling and Recovery**: Sometimes, downloads may fail due to network issues, server errors, or other technical reasons. We need a mechanism for error recovery, allowing users to retry failed downloads.

5. **Archival and Preservation**: For archival purposes or personal collections, it's important to have a reliable mechanism to update and maintain local copies of online content. Users should be able to preserve the integrity of their collections and access the latest versions of the content they care about.


### Testing

[GitHub Actions](https://github.com/iiab/calibre-web/actions) runs these 2 workflows on every push and pull request, both on Ubuntu 26.04:

- [Integration tests](https://github.com/iiab/calibre-web/blob/master/.github/workflows/integration-test.yml) runs Calibre-Web without IIAB, and tests it with Chrome and Firefox.
- [Smoke test with IIAB install](https://github.com/iiab/calibre-web/blob/master/.github/workflows/iiab-install-smoke-test.yml) installs IIAB with Calibre-Web, and then tests it with Firefox.

The tests are in these folders:

- [tests/functional](https://github.com/iiab/calibre-web/tree/master/tests/functional): mostly browser tests using Selenium — home page, login, uploading e-books and creating users.  (Downloading videos is not tested automatically.)
- [tests/unit](https://github.com/iiab/calibre-web/tree/master/tests/unit): unit tests

An earlier example, outside this repository: https://github.com/deldesir/tests/blob/main/test_yt_dlp_tbr.py

To run them yourself, see the [README](https://github.com/iiab/calibre-web#integration-tests).  It also explains how to [set up Calibre-Web without IIAB](https://github.com/iiab/calibre-web#setup-for-iiab-less-calibre-web).


## :wrench: Installation

As of December 2026, the Multipass virtual machine (VM) system is the easiest way to install everything!

0) Install [Multipass 1.17.2+](https://canonical.com/multipass/install) onto a Linux, Windows or Mac computer with at least 8 GB RAM (WARNING: Windows 11 Pro effectively consumes about 7 GB for the OS itself, and so requires that your computer have 12+ GB RAM!)

   Pre-releases of Multipass 1.18 also work well.  Either way, verify you have a [very recent version of Multipass](https://github.com/canonical/multipass/tags) <!-- https://github.com/canonical/multipass/releases --> by running:

   ```
   multipass version
   ```

   WARNING: <!-- Windows prevents Multipass from starting, if your local network is not designated as "private".**  ALSO NOTE: --> Older PCs and laptops require you turn on Hardware "VIRTUALIZATION" or "SVM Mode" or "Intel-VT" or "Intel-VTx" or "AMD-V" in your computer's BIOS settings — e.g. turn on your computer and IMMEDIATELY (as black screen appears!) hit DEL, ESC, F1, F2, F8, F10 or F12 ([instructions](https://youtu.be/Bo5IqUXvyxQ?t=72)).

<!-- **WARNING: Windows 11 "Pro" works best, as Windows 11 "Home" [also requires](https://documentation.ubuntu.com/multipass/en/latest/explanation/driver/#supported-drivers) VirtualBox to be installed.**  CAUTION: The older Windows 10 Pro can work, but avoid it if possible (advanced Multipass features will fail).  <!-- Either way, IF YOU DO NOT FULLY UPDATE WINDOWS, EXPECT MULTIPASS TO FAIL!  BEFORE INSTALLING MULTIPASS, use [Windows Update](https://support.microsoft.com/en-us/windows/update-windows-3c5ae7fc-9fb6-9af1-1984-b5e0412c556a) to fully update your PC/laptop.** --> <!-- Your PC/laptop MUST be connected to the Internet.  This may require a few reboots (do NOT install Multipass until your Windows PC/laptop is fully updated!) -->

<!-- 1) If you're on Linux, run:

   ```
   curl https://raw.githubusercontent.com/iiab/calibre-web/master/scripts/omg.yml > omg.yml
   ```
   _Or, if you're on Windows or macOS, create a text file called `omg.yml` and copy/paste the contents of [omg.yml](https://raw.githubusercontent.com/iiab/calibre-web/master/scripts/omg.yml) into that file._ -->

<!-- [cloud-init](https://cloudinit.readthedocs.io/en/latest/reference/examples.html) script -->

1) Install everything by running:

   ```
   multipass launch -n box -c 2 -m 2G -d 20G --cloud-init https://raw.githubusercontent.com/iiab/calibre-web/master/scripts/omg.yml
   ```

   (Just FYI the above creates an Ubuntu 26.04 VM, and then installs IIAB Calibre-Web inside the VM — by following a [very](https://github.com/iiab/calibre-web/blob/master/scripts/omg.yml) simple [/etc/iiab/local_vars.yml](https://wiki.iiab.io/go/FAQ#What_is_local_vars.yml_and_how_do_I_customize_it?) spec, that functions like [local_vars_unittest.yml](https://github.com/iiab/iiab/blob/master/vars/local_vars_unittest.yml))

   **WARNING: Keep the VM named `box` on Windows, to simplify your life!  Why?  As of 2026, Multipass requires that `/etc/hostname` (within any VM on Windows) never deviate from the original name of the VM ([#255](https://github.com/canonical/multipass/issues/255), [#3346](https://github.com/canonical/multipass/issues/3346)) — _otherwise the VM can never be rebooted!_**

   🍒 GURU TIPS 🍒

   If you need to create a 2nd IIAB VM on Windows, then set `iiab_hostname:` in the VM's [/etc/iiab/local_vars.yml](https://wiki.iiab.io/go/FAQ#What_is_local_vars.yml_and_how_do_I_customize_it%3F) before installing IIAB — to the exact same hostname originally set by Multipass.  RECAP: `/etc/hostname` MUST match the original Multipass name, before rebooting the VM!

   NOTE: Windows continues for years to [regularly damage](https://learn.microsoft.com/en-us/answers/questions/632301/hyper-v-default-switch-corrupts-hosts-ics-and-dns) its own networking file `C:\WINDOWS\System32\drivers\etc\hosts.ics` creating a related nightmare for Multipass.  To further troubleshoot VM networking on Windows, please see [Multipass's tips](https://canonical.com/multipass/docs/latest/how-to-guides/troubleshoot/troubleshoot-networking/).

<!-- 2) If you're on Linux, Install everything by running:

   ```
   multipass launch 25.04 -n box -c 2 -m 2G -d 20G --cloud-init omg.yml
   ```

   (If you see `launch failed: Remote "" is unknown or unreachable`, run `sudo multipass find --force-update` per [#3464](https://github.com/canonical/multipass/issues/3464).)

   2a. Or if you're on Windows or macOS, install everything by running: Conversely on Windows or macOS — or if the above 25.04 does not work on Linux — use this older version instead:

   ```
   multipass launch -n box -c 2 -m 2G -d 20G --cloud-init omg.yml
   ```
-->

2) It should return you to the command-line within about 1-5 minutes.  That's your indication that a Multipass VM was just created.

   Get used to checking the VM's IP Address(es) regularly, by running: (a VM's IP Addresses can change!)

   ```
   multipass list
   ```

   🍒 GURU TIP 🍒

   WARNING: If you're on Windows, avoid the top-most IP Address (in the output above) after rebooting the VM, as it's often stale and useless!  ([#3354](https://github.com/canonical/multipass/issues/3354))

3) IIAB Calibre-Web is now beginning to install (within your VM!)  To monitor its install progress, log into your VM:

   ```
   multipass shell box
   ```

   And then run:

   ```
   sudo tail -f /var/log/cloud-init-output.log
   ```

   You'll know it's done (e.g. 2-to-20 minutes later) when (A) the scrolling output stops, and (B) you see "INTERNET-IN-A-BOX (IIAB) SOFTWARE INSTALL IS COMPLETE" with IP Address(es) ~10 lines below, and then ~10 more lines below that (C) you see at the very bottom an **entirely bogus message, falsely claiming:** "HIT [Enter] TO REBOOT, CONFIRMING YOU'VE "photographed" THE ABOVE PARAGRAPHS: /usr/sbin/iiab: line 617: /dev/tty: No such device or address"

4) After software install is complete, use &lt;CTRL-C&gt; to break out of the above scrolling output.  This puts you back at your VM's Linux command-line interface.

   🍒 GURU TIPS 🍒

   The 7 IIAB-related commands below are 100% OPTIONAL — just if you're curious about other ways to monitor install progress — and confirm software install is complete:

   ```
   sudo -i                           # Change to superuser (root)
   pgrep iiab -a                     # Are IIAB installer programs still running?
   iiab-apps-to-be-installed
   cat /etc/iiab/iiab_state.yml
   tail -f /opt/iiab/iiab/iiab-install.log    # A watched pot never boils, so use <CTRL-C> to break out! 🫖
   ls -lt /etc/iiab/install-flags    # LOOK FOR "iiab-complete" (which confirms software install is complete)
   iiab-summary
   ```

5) Open a browser and visit: http://box/books

   _Change "box" in the URL above, to one of your VM's IP Addresses that appear near the bottom of `/var/log/cloud-init-output.log` or `iiab-summary` output above.  Likewise you can run `hostname -I` within your VM to do the exact same thing, showing your VM's IP Address(es)._

   Alternatively, your VM's IP Address(es) can be obtained from a completely separate Terminal window on your Host PC or Mac, by running `multipass list` — or use the more-detailed-but-less-reliable `multipass info box`.

   🍒 GURU TIPS 🍒

   On Windows, you can skip the IP Address entirely, using: http://box.mshome.net/books

6) Try it out!

   1) Click on **Guest** in the top-right of the web page to log in:

      Username: `Admin`<br>
      Password: `changeme`

   2) Click the **Download to IIAB** button on top, and paste in the URL of a short YouTube video (or URL of a very small YouTube channel/playlist).  Large channels/playlists can take a long time, as [explained above](#setting-the-maximum-number-of-videos-to-download).

      _Respect authors and creative people who are publishing learning content for your students.  Contact them directly if you have any doubts!  As with a school photocopier, it's your responsibility to learn about what [Educational Fair Use](https://en.wikipedia.org/wiki/Fair_use) is allowed (and is not allowed) in your country._

   3) After your download has begun, click the **Tasks** button on top, to monitor your ongoing downloads.

      _The page will update itself as downloads progress (so you don't need to reload/refresh your browser)._

   4) Finally, click **Internet in a Box** in the top-left, to explore books/videos as a student.  Check out the **Shelves** (left side of page, near the bottom) if you've downloaded any YouTube channels or playlists.

      _Get to know Calibre-Web using [IIAB Tips](https://github.com/iiab/iiab/tree/master/roles/calibre-web#calibre-web-readme) — more tips will be added very soon, based on [your feedback!](https://github.com/iiab/iiab/discussions)_

<!-- Background/earlier instructions: https://github.com/deldesir/calibre-web-old/pull/12#issuecomment-1648625517 -->


### Upgrading

Do you have an Internet-in-a-Box with a **very recent** version of [Calibre-Web already installed](https://github.com/iiab/calibre-web/wiki#wrench-installation) ?

If so, use [iiab-update](https://github.com/iiab/iiab/blob/master/scripts/iiab-update) to [upgrade](https://wiki.iiab.io/go/FAQ#Can_I_upgrade_IIAB_software%3F) to the latest (video-enhanced version of) IIAB Calibre-Web in about 1 minute, by running:

```
sudo iiab-update -f
```

This requires an operating system that IIAB still supports.  Otherwise `iiab-update` stops early and shows a link to [IIAB Platforms](https://github.com/iiab/iiab/wiki/IIAB-Platforms).  For example, Ubuntu 24.04 and Linux Mint 22 are no longer supported as of 2026-12-24.

`iiab-update -f` also stops if you have modified Calibre-Web's files (e.g. [constants.py](#setting-the-maximum-number-of-videos-to-download)) or switched to another git branch.

**If your Calibre-Web was installed before 2026-12-23**, run `sudo iiab-update` once without `-f`, as shown further below.  This also updates Calibre-Web's NGINX settings and its systemd service.

If your IIAB is a Multipass VM named `box`, you can automate the above from your Host PC:

```
multipass exec box -- sudo iiab-update -f
```

FYI both above approaches update your [/opt/iiab/iiab](https://github.com/iiab/iiab) as well.  If you **also** want OS apt updates and upgrading of (Ansible, Admin Console), then run the following instead: (takes a few more minutes!)

```
sudo iiab-update
```

If your IIAB is a Multipass VM named box, you can automate the above from your Host PC, and reboot the VM for good measure:

```
multipass exec box sudo iiab-update && multipass restart box
```

Finally, here are the older/manual steps for upgrading Calibre-Web, just for the record: (`runrole` also runs `git pull` on Calibre-Web itself, but does not upgrade library if it's already installed)

```
sudo -i
cd /opt/iiab/iiab
git pull https://github.com/iiab/iiab --no-rebase --no-edit
./runrole --reinstall calibre-web
```

In all cases, please [back up everything](https://github.com/iiab/iiab/tree/master/roles/calibre-web#back-up-everything) — to protect your books and videos/media as necessary!


### How do I test a pull request (PR) ?

1. Start with any Internet-in-a-Box where a very recent version of [IIAB Calibre-Web is already installed](#wrench-installation).
2. Choose a [pull request](https://github.com/iiab/calibre-web/pulls) and note its number.  Let's say you want to test PR #407 (just as an example!)
3. Shell into your IIAB (e.g. run `multipass shell box`).  Or use ssh if you prefer.
4. Run these 3 commands within your IIAB VM, replacing `407` with your own PR's number:

   ```
   cd /usr/local/calibre-web-py3
   sudo git pull https://github.com/iiab/calibre-web pull/407/head --no-rebase --no-edit
   sudo iiab-update -f
   ```

   If the "git pull" command above requires an email address, go ahead and set **any** email address, e.g. run: `sudo git config --global user.email "albert@einstein.edu"`

   Finally, here are the older/manual steps, just for the record:

   ```
   sudo -i
   cd /usr/local/calibre-web-py3
   git pull https://github.com/iiab/calibre-web --no-rebase --no-edit
   git pull https://github.com/iiab/calibre-web pull/407/head --no-rebase --no-edit
   cd /opt/iiab/iiab
   git pull https://github.com/iiab/iiab --no-rebase --no-edit
   ./runrole --reinstall calibre-web    # Though "systemctl restart calibre-web" is sometimes enough!
   ```


### Can I transplant an old Calibre-Web and its content, to a new IIAB?

The safest approach is to transplant the older Calibre-Web and all of your content _together._

WARNING: Do not upgrade Calibre-Web!

1. Install the latest IIAB Calibre-Web onto your NEW IIAB.  (Ironically, it won't actually be used.  Most crucially, this installs xklb, yt-dlp and Deno.)  Then:
   1. Run `sudo systemctl stop calibre-web`
   2. Run `sudo mv /library/calibre-web /library/calibre-web.bkp`
2. On your OLD IIAB, run `sudo systemctl stop calibre-web`
   1. Copy the older `/library/calibre-web` (including all of its contents) to your NEW IIAB, ideally using `rsync -av` to carefully preserve all permissions etc.
3. Reboot your NEW IIAB, and try it!


## Troubleshooting

If **YouTube downloads** fail:

- First upgrade, by running: `sudo iiab-update -f`
- If the error says "No supported JavaScript runtime could be found", then Deno is missing.  Check it by running `deno --version`, and see [xklb and yt-dlp Installation](#xklb-and-yt-dlp-installation).
- If the error says "Sign in to confirm you're not a bot", YouTube is refusing your Internet connection's IP address ([#243](https://github.com/iiab/calibre-web/issues/243)).
- YouTube changes often.  See [#346](https://github.com/iiab/calibre-web/issues/346) and [yt-dlp's own issues](https://github.com/yt-dlp/yt-dlp/issues).

If the **Download to IIAB** button (or similar features) fail for you, in a repeated way:

- Please open your browser's console by pressing **F12** (or `CTRL`+`SHIFT`+`J`, or `⌘`+`OPTION`+`J`) and then click **Console**.

- Please post screenshots of BOTH (1) what is not working, and (2) the console's error messages — into a **New issue** (click the green button) after you log into: [github.com/iiab/calibre-web/issues](https://github.com/iiab/calibre-web/issues)

- You can also inspect Network activity, in your browser console's **Network** tab:
    - Look for requests related to the download process.
    - Check for any requests marked as failed or with error status codes (4xx or 5xx).
    - Pay attention to the response headers and content for potential error messages.


### How do I check logs?

First, click the **Tasks** button (to the right of **Download to IIAB**) to see error messages from particular downloads that might have failed.

Also, look into these log files:

- `/var/log/calibre-web.log` (tips below, if you want to change this)
- `/var/log/xklb.log` for video downloads and yt-dlp updates
- Run `journalctl -u calibre-web`
- Run `sudo iiab-diagnostics` to collect recent lines from all of the above, with version numbers, into a single file.  It then asks whether to publish that file on a public website
- See also Calibre-Web's `-o <logfile>` command-line option, that's officially part of Calibre-Web [0.6.21+](https://github.com/janeczku/calibre-web/releases/tag/0.6.21) since 2023-10-21
- See also [Calibre-Web's logging documentation](https://github.com/janeczku/calibre-web/wiki/Configuration#logfile-configuration) as mentioned within [github.com/iiab/iiab/tree/master/roles/calibre-web#backend](https://github.com/iiab/iiab/tree/master/roles/calibre-web#backend)
  1. To change Calibre-Web logging, log in to Calibre-Web (e.g. http://box.lan/books) then click **Admin** (by Tasks button, on top) **> Configuration / Edit Basic Configuration > Logfile Configuration**
  2. Then change these 2 settings: (IIAB already sets them as follows)
     1. Log Level: `DEBUG`
     2. Location and name of logfile: `/var/log/calibre-web.log`


### What /tmp folders are used?

- `/library/downloads/calibre-web/` e.g. to download larger items like videos, before moving them into /library/calibre-web/* — 2026 CLARIFICATION: Calibre-Web [uploads to the temp folder](https://github.com/search?q=repo%3Aiiab%2Fcalibre-web+upload&type=code) so we set the temp folder for the process to be one on disk ([PR #4417](https://github.com/iiab/iiab/pull/4417)) rather than tmpfs.

- In the past, `/tmp/calibre_web/` was used for covers/thumbnails, and possibly also eBooks like test.pdf or test.epub etc, using hash-like filenames [e.g. random-sequences of characters] initially.


### Known Issues

Please if you possibly can, help us work on these important [known issues](https://github.com/iiab/calibre-web/issues) !

These were confirmed on 2026-12-25, by testing or by reading the source code.  Each has a proposed change that is not yet merged:

| Problem | Proposed fix
|---------|-------------
The **Manage Custom Properties** page fails with "500 Internal Server Error". | [PR #387](https://github.com/iiab/calibre-web/pull/387)
MKV videos cannot be uploaded on Ubuntu 26.04. | [PR #407](https://github.com/iiab/calibre-web/pull/407)
Playlists are sorted by views per day, instead of keeping their own order. | [PR #409](https://github.com/iiab/calibre-web/pull/409)
Uploading a video with `[` and `]` in its file name fails with "500 Internal Server Error", if nobody has used **Download to IIAB** yet. | [PR #410](https://github.com/iiab/calibre-web/pull/410)
Downloading a video again adds a second copy. | [PR #411](https://github.com/iiab/calibre-web/pull/411)
Covers are cropped to a square, which cuts off the sides of wide video covers. | [PR #413](https://github.com/iiab/calibre-web/pull/413)
Downloaded videos have no language. | [PR #414](https://github.com/iiab/calibre-web/pull/414)
