# Calibre-Web

_Build your own "YouTube/Vimeo[*] Learning Library" using Internet-in-a-Box!_

[*] We aim to help educators download the videos and audio recordings they truly need, from [almost 2000 websites](https://github.com/yt-dlp/yt-dlp/blob/master/supportedsites.md).

[Calibre-Web](https://github.com/iiab/iiab/blob/master/roles/calibre-web/README.rst#calibre-web-readme) (initial release 2015) is an exceptional tool based on [Calibre](https://calibre-ebook.com/) (initial release 2006) for organizing, converting, reading and listening to e-books.  Starting in 2023/2024, this is being modified for [Internet-in-a-Box (IIAB)](https://internet-in-a-box.org/) to not only allow you to collect and organize digital books — but also the learning videos, audiocasts and images most needed by your community or family — all thanks to Calibre-Web's familiar and intuitive interface!

<!-- This wiki is designed to guide you through the new features we added and help you get the most out of this enhanced version. You'll find detailed instructions on how to install and use the new features, how to configure them to suit your preferences, and answers to frequently asked questions. -->

1. [About](#about)
   1. [E-books and Audiobooks](#e-books-and-audiobooks)
   2. [Videos and Images](#videos-and-images)
   3. [Don't judge a book by its Cover!](#dont-judge-a-book-by-its-cover)
2. [Download Online Media](#download-online-media)
   1. [Setting the Maximum Number of Videos to Download](#setting-the-maximum-number-of-videos-to-download)
   2. [Tweaking Video Quality](#tweaking-video-quality)
   3. [Warning about overweight videos!](#warning-about-overweight-videos)
3. [Backend](#gear-backend)
   1. [xklb and yt-dlp Installation](#xklb-and-yt-dlp-installation)
   2. [Integration of xklb in Calibre-Web](#integration-of-xklb-in-calibre-web)
   3. [Key Components of editbooks.py and download.py](#key-components-of-editbookspy-and-downloadpy)
   4. [Two evolving efforts as of 2023-11-07](#two-evolving-efforts-as-of-2023-11-07)
   5. [[TODO] Supporting redownloading videos with the same ID](#todo-supporting-redownloading-videos-with-the-same-id)
   6. [Testing](#testing)
4. [Installation](#wrench-installation)
   1. [Upgrading](#upgrading)
   2. [How do I test a pull request (PR) ?](#how-do-i-test-a-pull-request-pr-)
   3. [Can I transplant an old Calibre-Web and its content, to a new IIAB?](#can-i-transplant-an-old-calibre-web-and-its-content-to-a-new-iiab)
5. [Troubleshooting](#troubleshooting)
   1. [How do I check logs?](#how-do-i-check-logs)
   2. [What /tmp folders are used?](#what-tmp-folders-are-used)
   3. [Known Issues](#known-issues)


## About

### E-books and Audiobooks

Calibre-Web's longstanding support for E-books and audiobooks is what makes it great!

Administrators can fine-tune which such file formats are allowed after logging in to Calibre-Web, under **Admin > Edit Basic Configuration > Feature Configuration** — by adding or removing file formats in the **Allowed Upload Fileformats** section.

🍒 GURU TIP 🍒

The **Enable uploads** checkbox should already be set, for the Admin account (e.g. teachers!)  But feel free to also enable uploads/downloads on a per-user basis, e.g. if a student co-librarian is helping everyone manage the collection?  (N.B. This checkbox might be renamed to **Enable adding content** in future.)


### Videos and Images

Internet-in-a-Box is extending Calibre-Web's E-book and audio capabilities — by adding support for common video and image formats.

The aim is to help you organize the most meaningful learning videos, illustrations and photos — rather than just traditional books.  <!-- the file formats traditionally associated with... manage their media, ensuring a smooth reading experience directly in their browser. -->

Below is a list of the media formats (proposed in [EXTENSIONS_AUDIO, EXTENSIONS_VIDEO, EXTENSIONS_IMAGE](https://github.com/iiab/calibre-web/blob/cce14bfa0df86ae3e0adbfdaaa8a45a76ad106fb/cps/constants.py#L154-L156)) we've been working on to ensure full support, including upload, playback and display of associated [covers a.k.a. thumbnails a.k.a. posters](https://github.com/iiab/calibre-web/wiki#dont-judge-a-book-by-its-cover):

**Video formats:**

| Video format | Upload | Playback | Cover
|--------------|--------|----------|------
MP4 | Supported | Supported | Supported
WEBM | Supported | Supported | Supported
... | ... | ... | ... 

As of Q4 2023, rarely used video formats (e.g. MKV, AVI... ?) were increasingly being [removed from browsers](https://phoronix.com/news/Mozilla-Eyes-Dropping-Theora).  We too try to follow these norms.  Design will evolve per community needs — see discussion on ["Remove unsupported formats" (PR #16)](https://github.com/iiab/calibre-web/pull/16).

_In short for video, we strongly recommend MP4 or WebM in most all cases, as these can be played without hassle in most browsers._

**Image formats:**

| Image format | Upload | Display | Cover
|--------------|--------|----------|------
JPG | Supported | Supported | Supported
JPEG | Supported | Supported | Supported
PNG | Supported | Not yet supported | Not yet supported
GIF | Not yet tested | Not yet tested | Not yet tested
[SVG](https://github.com/openzim/python-scraperlib/issues/113) | Not yet tested | Not yet tested | Not yet tested
MPEG | Not yet tested | Not yet tested | Not yet tested
WEBP | Not yet tested | Not yet tested | Not yet tested

**Audio Formats:**

[Provide link/context for audiobook/podcast/music browser norms, mentioning those [removing {ogg,wav} support for MP3](https://github.com/canonical/lxd/pull/12383) ?]

**E-book Formats:**

[Provide link/context around modern & evolving norms!]


### Don't judge a book by its Cover!

Major websites like YouTube and Vimeo typically offer static image cover art to showcase each video/song/podcast/etc.  In other cases, we will try to auto-extract cover art (a.k.a. thumbnail, a.k.a. poster) from the beginning of videos, using [FFmpeg](https://ffmpeg.org/).

Whereas for illustrations, maps and photos, the image itself can automatically be turned into cover art.

We crop rectangular cover art so that it fits into a square ([PR #80](https://github.com/iiab/calibre-web/pull/80)) allowing users to browse video/book titles, similar to the squares appearing in Google Photos' mobile app.  CLARIFICATION: We avoid [letter-boxing](https://en.wikipedia.org/wiki/Letterboxing_(filming)), as that "archivist's approach" shrinks cover art too much.

How is cover art chosen?  The 5-step write-up below is not yet complete (e.g. it only applies to "Download to IIAB" button) but it's a start:

If a matching cover is found in the video file's directory, it is set as the cover; otherwise, a default cover is used. Here is how it's done in https://github.com/iiab/calibre-web/blob/b9b057edb744f2751096782981b84961f645a668/cps/uploader.py#L273-L286:

1. Check Directory Existence

The function first checks whether the directory of the video file exists:

```python
if os.path.isdir(os.path.dirname(row['path'])):
```

2. Iterate Through Files

It then iterates through each file in the video file's directory:

```python
for file in os.listdir(os.path.dirname(row['path'])):
```

3. Check for Suitable Cover Image

For each file, the function checks if it meets the criteria for a suitable cover image (by checking if the cover image is named after the `video_id`):

```python
if file.lower().endswith(('.webp', '.jpg', '.png', '.gif')) and os.path.splitext(file)[0] == video_id:
```

4. Set Cover File Path

If a suitable cover image is found, the cover file path is set, and the loop breaks:

```python
cover_file_path = os.path.join(os.path.dirname(row['path']), file)
break
```

5. Handle No Cover Found

If no suitable cover file is found, a default cover file path is set:

```python
else:
    log.warning('Cannot find thumbnail file, using default cover')
    cover_file_path = os.path.splitext(tmp_file_path)[0] + '.cover.jpg'
```


CAUTION: Calibre-Web sneakily renames each .webp cover file (originating from yt-dlp) to cover.jpg (https://github.com/iiab/calibre-web/blob/348651c55f6c3227edbc8c35b6d50b283eac1195/cps/editbooks.py#L933), even despite graphic internals remaining WebP!  This is very sloppy, but as of May 2024 we're going to continue to live with this (respecting Calibre-Web's awkward-but-still-functional upstream decision).


## Download Online Media

We support downloading from popular videos platforms like YouTube and Vimeo. For YouTube, our support extends to a wide range of URLs, making it incredibly versatile:

- Standard video URLs (e.g., https://www.youtube.com/watch?v=KFVdHDMcepw)
- Short URLs (e.g., "youtu.be/KFVdHDMcepw")
- Playlists URLs (e.g., https://www.youtube.com/playlist?list=PLJicmE8fK0EiFngx7wBddZDzxogj-shyW)
- Individual video URLs from playlists (e.g., https://www.youtube.com/watch?v=KFVdHDMcepw&list=PLJicmE8fK0EiFngx7wBddZDzxogj-shyW&pp=iAQB)
- Playlists of playlists (e.g., https://www.youtube.com/@TEDEd/playlists)
- Channel URLs (e.g., https://www.youtube.com/@TEDEd)

For Vimeo, while experimental, we can handle basic URLs. Do note that Vimeo covers are not currently working.

After you log into Calibre-Web (at http://box/books), a **Download to IIAB** button is displayed near the top of the page (if your Calibre-Web user's role allows for it). This works a bit like the command-line tool [calibredb](https://manual.calibre-ebook.com/generated/en/calibredb.html) but in a friendlier way, allowing you to directly import the educational videos (and their metadata) that your students need.

If after clicking **Download to IIAB** you specify the URL for a YouTube channel or playlist or similar, a Calibre-Web bookshelf will be auto-created to store them. If the bookshelf name is already taken, a numbered suffix will be added to create a unique bookshelf name. Finally, a suitable subset of the channel or playlist's videos (e.g., 100 videos) will be added to the bookshelf, one at a time, over ensuing minutes (or hours if necessary!)

Important metadata associated with every downloaded video/playlist/channel is retained automatically, for teachers/students and all.

<!-- The challenge is not so much downloading of video(s) themselves, but rather how to store associated metadata in (or alongside) Calibre-Web's metadata.db database.  At first glance, the [xklb](https://github.com/chapmanjacobd/library/) command-line application seems a great candidate to enable ETL-like integration / translation as follows: -->

The [xklb](https://github.com/chapmanjacobd/library/) command-line application ([summary](https://github.com/chapmanjacobd/library/blob/7731c597669a94c67579cdf0c913e215d7f1cd14/xklb/__main__.py#L10-L125), [usage](https://github.com/chapmanjacobd/library#usage), explained further below) enables ETL-like integration / translation — building on xklb's [tubeadd](https://github.com/chapmanjacobd/library#tube-add) and [download](https://github.com/chapmanjacobd/library#download) features to import useful video/playlist/channel metadata.

<!-- - Copy tables between xklb and Calibre-Web databases: simply define an interface to convert xklb tables to Calibre-Web tables.
Update or supplement `/library/calibre-web/metadata.db` with critical missing table(s) / field(s) like duration, size, views... -->

<!-- There is also this enhanced functionality added for managing online media by automatically creating bookshelves when the URL denotes a collection, such as a YouTube channel or playlist. Additionally, if the collection name is not unique, a numbered suffix is added to distinguish between multiple collections.

After the bookshelf is created, downloaded videos are dynamically added to it. This feature ensures that your educational content remains categorized and relevant without the need for too much manual intervention. -->


### Setting the Maximum Number of Videos to Download

When you submit a playlist URL containing more than 100 videos, Calibre-Web automatically sorts these videos in the background based on their views per day, leveraging metadata stored in the xklb-metadata.db database. Following this sorting process, Calibre-Web proceeds to download the top 100 videos from the playlist and organizes them into a bookshelf named after the playlist title as explained in the [previous section](#download-online-media).

Even if a playlist contains 100 or fewer videos, Calibre-Web still performs sorting based on views per day. This ensures that the most relevant and popular content is prioritized for download.

To tailor this behavior according to your specific needs, such as accommodating playlists with more or less videos, you can customize the maximum number of videos to download by following the steps below:

1. After installing Calibre-Web, locate the file `constants.py` in the installation directory. Typically, this file is located at `/usr/local/calibre-web-py3/cps/constants.py`.

2. Open `constants.py` in a text editor of your choice.

3. In `constants.py`, find the line that defines `MAX_VIDEOS_PER_DOWNLOAD`. This should be around line 52.

4. Modify the value assigned to `MAX_VIDEOS_PER_DOWNLOAD` according to your preference. The default value is 100. Change it to your desired maximum number of videos to download.

5. Save the changes to `constants.py`.

6. Restart the Calibre-Web service to apply the changes. You can do this using the appropriate command for your system, such as `sudo systemctl restart calibre-web`.

By following these steps, you can customize the maximum number of videos that Calibre-Web will download when using the **Download to IIAB** button.


### Tweaking Video Quality

Which video/audio compression should be chosen?  [Low-income educators](https://github.com/iiab/calibre-web/issues/58#issuecomment-1841292811) can no longer be ignored, in every country.  So our 3 goals are:

1. Avoid **Bloated Media Files** that ["sabotage"](#warning-about-overweight-videos) SD cards, drives, Wi-Fi bandwidth, personal devices AND civic action (interpersonal/family learning) in low-income communities.
2. **Vivid Learning Videos** with non-blurry whiteboards/blackboards, clear illustrations, and life-like nature/science visualizations.
3. For blind users especially, reasonably **Comfortable Audio Quality**.

Thanks to the discussion at [yt-dlp #5169](https://github.com/yt-dlp/yt-dlp/issues/5169), [/usr/local/bin/lb-wrapper](https://github.com/iiab/calibre-web/blob/master/scripts/lb-wrapper) is evolving (based on [PR #60](https://github.com/iiab/calibre-web/pull/60), [PR #62](https://github.com/iiab/calibre-web/pull/62) and [PR #63](https://github.com/iiab/calibre-web/pull/63)) towards a target (viewing) bitrate of 1000 kbit/s.

Aligning codecs is a moving target with no perfect solution (definitely an art more than a science, evolving year by year!)  If you happen to be a video/audio professional which concrete suggestions for low-income educators — we ask you to please [email](https://internet-in-a-box.org/contributing.html) or [post](https://github.com/iiab/iiab/discussions) — helping us to get this right for all countries!

<!-- It allows for flexibility by considering various formats but still prioritizes quality aspects like resolution and bitrate. -->

In the past, we've also considered yt-dlp options like:

`--prefer-free-formats`: Prefer video formats with free containers over non-free ones of same quality.  WARNING: MP4 patents expired around 2018 (after 20 years) so this flag is currently quite flawed, regardless of its original (debatable) merits.

`--format best`: Requests best available quality for both video and audio, which yt-dlp [defines](https://github.com/yt-dlp/yt-dlp/blob/master/README.md#sorting-formats) as `--format-sort lang,quality,res,fps,hdr:12,vcodec:vp9.2,channels,acodec,size,br,asr,proto,ext,hasaud,source,id` as of 2023-12-14.

`--format-sort 'res:720,tbr~2000'`: Using `--format-sort` allows you to change the criteria for being considered the "best" (WARNING: this behaves very differently, based on whether-or-not you ALSO include `--format best` !)  Either Way: This particular example would instruct yt-dlp to sort the available formats based on resolution primarily, and TBR bitrate secondarily.  Firstly, it prefers formats with a resolution similar to 720p: `res:720` prefers larger videos, but no larger than "720p" — and the smallest video if there are no videos less than "720p" (CLARIFICATION: `res:720` actually refers to the minimum dimension, e.g. allowing for vertical videos, that are 720 pixels wide instead of 720 pixels high).  Secondarily, this example then favors viewing TBR bitrates of approximately 2000 kbit/s (`tbr~2000`).

`--format 'bestvideo[height<=720]+bestaudio/best[height<=720]'`: To understand how this works, see [yt-dlp docs](https://github.com/yt-dlp/yt-dlp/blob/master/README.md#format-selection) and their [examples](https://github.com/yt-dlp/yt-dlp/blob/master/README.md#format-selection-examples).


## Warning about overweight videos!

Local community videos should be compressed BEFORE uploading them to IIAB!  Of course, impatient/naive educators or parents will nevertheless sometimes try to upload "overweight videos" (HD, Ultra HD, etc) directly from their phones to IIAB.

To help impatient/naive uploaders recover (after they unwittingly pollute IIAB's storage/drive, or worse jam up IIAB's Wi-Fi learning hotspot), Band-Aid workarounds like FFmpeg post-processing within IIAB might be considered in future.

Of course putting such videos on a diet is NOT easy on low-end IIAB Raspberry Pi CPU's (in low-income regions without steady electricity especially!)

**So: educating educators showing them how to _compress their own videos in advance_ (on their own phones, or even by sending their videos thru WhatsApp) is critical to keeping videos lightweight!** ✅

2024-01-01 WARNING: Long videos and large channels/playlists do not yet work ([#79](https://github.com/iiab/calibre-web/issues/79)).


## :gear: Backend

### xklb and yt-dlp Installation

IIAB Calibre-Web installs [xklb](https://github.com/chapmanjacobd/library) (a.k.a. "library"), which also installs [yt-dlp](https://github.com/yt-dlp/yt-dlp).

This integration of **xklb** and **yt-dlp** provides a robust backend solution for downloading and organizing learning video downloads.  These help <!-- streamline handling of media from sources like YouTube, --> validate URLs for download, and allow searching thru video subtitles/captions/transcripts/lyrics:

- **Online Video Download Support:** Described in [#7](https://github.com/iiab/calibre-web/issues/7), and implemented by [PR #6](https://github.com/iiab/calibre-web/pull/6).
- **Download Tasks Tracking:** Described in [#8](https://github.com/iiab/calibre-web/issues/8) and [#9](https://github.com/iiab/calibre-web/issues/9), implemented by [PR #10](https://github.com/iiab/calibre-web/pull/10), and improved with [PR #18](https://github.com/iiab/calibre-web/pull/18).
- Searching thru video subtitles/captions/transcripts/lyrics — expected Q3 2024: [PR #244](https://github.com/iiab/calibre-web/pull/244)

<!-- Support online video download: [PR deldesir/calibre-web-old#28](https://github.com/deldesir/calibre-web-old/pull/27) -->
<!-- **Fixes for URL Validation and Author Name:** Resolved in [PR deldesir/calibre-web-old#28](https://github.com/deldesir/calibre-web-old/pull/28) -->

🍒 GURU TIPS 🍒

If you must install them manually (xklb a.k.a. "library", and yt-dlp), simply run:

```bash
sudo -i
apt update
apt install pipx -y
pipx install library
ln -s /root/.local/bin/lb /usr/local/bin/lb
```

Instead of the above 2 lines, this can also work:<br>
(but if so, remember to prepend every subsequent [pipx](https://realpython.com/python-pipx/) command with `PIPX_HOME=/opt/pipx PIPX_BIN_DIR=/usr/local/bin`)

```bash
PIPX_HOME=/opt/pipx PIPX_BIN_DIR=/usr/local/bin pipx install library
```

For a quick test of xklb functionality:

```bash
lb tubeadd test.db https://youtu.be/6GI0zANA3S4
```

If you upgrade xklb, its internal dependencies (such as yt-dlp) also need to be updated.  Unfortunately, the approach below often fails to upgrade yt-dlp: (e.g. if xklb itself does not have an upgrade available)

```bash
pipx upgrade --include-injected library
```

So here's a much better method: (ensuring both yt-dlp and xklb get upgraded, no matter which-or-both have an upgrade available)

```bash
pipx reinstall library
```

To revert to a prior version, e.g. 4.1.0:

```bash
pipx install --force library==4.1.0
```

Alternative method: (slower but guaranteed!)

```bash
pipx uninstall library
pipx install library==4.1.0
```

To check xklb version:

```bash
lb --version
pipx list | grep library
```

To check yt-dlp version:

```bash
yt-dlp --version                                              # e.g. if /usr/local/bin/yt-dlp symlink exists
/root/.local/pipx/venvs/library/bin/yt-dlp --version          # e.g. on Ubuntu 23.10 and Debian 12
/root/.local/share/pipx/venvs/library/bin/yt-dlp --version    # e.g. on Ubuntu 24.04+ and Debian 13+
```

You can verify that your yt-dlp version _roughly corresponds_ with the version specified in xklb's [uv.lock file](https://github.com/chapmanjacobd/library/blob/main/uv.lock#L5891-L5920), for example yt-dlp "stable" version `2026.10.21` as of [November 27, 2026](https://github.com/chapmanjacobd/library/blob/8f3949059a535ceb6d4312f78fe60fab1ea2781a/uv.lock#L5891-L5920).

Finally, yt-dlp offers [2 other release channels (nightly, master)](https://github.com/yt-dlp/yt-dlp#update-channels) if you need the bleeding edge!  If so, please read their [pip install tips](https://github.com/yt-dlp/yt-dlp/wiki/Installation#with-pip) and run `pipx inject -h` for detailed help.  For example, if you want to upgrade yt-dlp to their ["nightly" release channel](https://pypi.org/project/yt-dlp/#history), run:

```
pipx inject --pip-args="--upgrade --pre" -f library yt-dlp[default]
```

If you choose the "nightly" rolling release of yt-dlp, also consider installing it **automatically** during your IIAB Calibre-Web initial install ([example](https://github.com/iiab/iiab/blob/411240da746fdebc607a61cbe6d5b806f289d498/roles/calibre-web/tasks/install.yml#L90-L114)), and **regularly** upgrade it using the [iiab-update](#upgrading) command ([example](https://github.com/iiab/iiab/blob/ae2327e23a25f7ec247139e17eead3cac6bfe8b4/scripts/iiab-update#L63-L67)).


### Integration of xklb in Calibre-Web

**xklb** (a.k.a. "library") is integrated (as an external subprocess) into Calibre-Web, enabling the creation of an additional database (`/library/calibre-web/xklb-metadata.db`) to store additional metadata that Calibre-Web was not originally designed for — e.g. captions/subtitles/transcripts/lyrics.  <!-- media information in metadata fields or indices. This integration facilitates the management of media content within Calibre-Web by gathering data and organizing it effectively for easy access and retrieval. -->

**UNRESOLVED: Will audiobooks sometimes violate the assumption that all transcripts are stored on the xklb side (xklb-metadata.db) ?  If so, where exactly will these transcripts be stored on the Calibre-Web side (metadata.db ?) — and how will they be searchable?**

ASIDE: Two associated database files (`xklb-metadata.db-shm` for shared memory and `xklb-metadata.db-wal` for rollback journal) are temporary and [can generally be ignored](https://stackoverflow.com/questions/7778723/what-are-the-db-shm-and-db-wal-extensions-in-sqlite-databases).

#### 1. Creating a Database for Media Information

The integration process involves the automatic setup of `xklb-metadata.db` within Calibre-Web to store information related to the media content when a URL is provided via the _Download to IIAB_ button. In the background, an external script (lb-wrapper) is run, ensuring the following command is run on behalf of the user, creating and updating the database:
    `lb tubeadd <database> url -vv`.
This database is designed to catalog metadata fields or indices that encompass essential details about the media, such as title, description, duration, and more.

#### 2. Updating the Database upon Download Requests

Upon receiving download requests for media files with 
    `lb dl <database> --video --search <url or search query> --format best --format-sort 'tbr~1000' --write-thumbnail --subs --live --live-from-start -o <outtmpl> -vv`
([example](https://github.com/iiab/calibre-web/blob/4764a6188800ad0d281db3ae77c1cc732ad652a9/scripts/lb-wrapper#L100)) the integration enables automatic updating of the database. This update process involves registering information about the downloaded media, including paths to the downloaded files. The database is structured to accommodate this new data.

#### 3. Implementing Custom Code for Information Extraction and File Management

The integration allows users to implement custom code to extract specific information from the media and manage the associated files. By leveraging user-defined scripts or code snippets, it becomes possible to extract targeted details from the media content and efficiently move the files to the Calibre-Web library directory: `/library/calibre-web/`

_NB_ Here's a great way to see the actual content (e.g. schema and tables) of any .db (i.e. SQLite) file:

- Run as root: `PIPX_HOME=/opt/pipx PIPX_BIN_DIR=/usr/local/bin pipx install datasette`
- Run as root: `datasette /library/calibre-web/xklb-metadata.db -h 0.0.0.0 -p 8080`
- Then browse to: http://box:8080


### Key Components of editbooks.py and download.py

When a user initiates a download, a task is triggered calling xklb in the background. This task is set up in [download.py](https://github.com/iiab/calibre-web/blob/master/cps/tasks/download.py) which is [can also be?] called from [editbooks.py](https://github.com/iiab/calibre-web/blob/master/cps/editbooks.py). It is executed through a Python subprocess, using bash script: [/usr/local/bin/lb-wrapper](https://github.com/iiab/calibre-web/blob/master/scripts/lb-wrapper)


### Two evolving efforts as of 2023-11-07

- [Use [Calibre-Web's] existing job queuing system for downloads (#9)](https://github.com/iiab/calibre-web/issues/9)
- [Automate bookshelves' creation and population (#11)](https://github.com/iiab/calibre-web/issues/11)


### [TODO] Supporting redownloading videos with the same ID

Currrently our fork of Calibre-Web doesn't support redownloading videos with the same ID because xklb will not attempt to download something if it has been downloaded before (see February 2024 discussion on [PR #125](https://github.com/iiab/calibre-web/pull/125)).  However, here are some good reasons why we must work on implementing this feature:

1. **Dynamic Content**: Video content on platforms like YouTube can be subject to [change](https://support.google.com/youtube/topic/9257530) due to various reasons such as updates, edits, or revisions by the content creator or platform administrators. Users may want to ensure they have the most up-to-date version of the content.

2. **Metadata Updates**: Video metadata, including titles, descriptions, and tags, may be [altered](https://support.google.com/youtube/answer/57404) over time. Users may need to fetch the latest metadata associated with the video, ensuring that their local copies remain synchronized with changes made on the platform.

3. **Bookshelf Management**: Videos often belong to multiple bookshelves, and users may want to download or update these videos individually or as part of a bookshelf.

4. **Error Handling and Recovery**: Sometimes, downloads may fail due to network issues, server errors, or other technical reasons. We need a mechanism for error recovery, allowing users to retry failed downloads.

5. **Archival and Preservation**: For archival purposes or personal collections, it's important to have a reliable mechanism to update and maintain local copies of online content. Users should be able to preserve the integrity of their collections and access the latest versions of the content they care about.


### Testing

Example, to be expanded upon, with CI/CD needing to become more automated soon: (using GitHub Actions, Ruff, Selenium, etc)

- https://github.com/deldesir/tests/blob/main/test_yt_dlp_tbr.py


## :wrench: Installation

As of November 2026, the Multipass virtual machine (VM) system is the easiest way to install everything!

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

   (Just FYI the above creates an Ubuntu 26.04 VM, and then installs IIAB Calibre-Web inside the VM — by following a [very](https://github.com/iiab/calibre-web/blob/a366a193b1697d3c8b14ba38d501d45ec8eaf54c/scripts/omg.yml#L9-L25) simple [/etc/iiab/local_vars.yml](https://wiki.iiab.io/go/FAQ#What_is_local_vars.yml_and_how_do_I_customize_it?) spec, that functions like [local_vars_unittest.yml](https://github.com/iiab/iiab/blob/master/vars/local_vars_unittest.yml))

   **WARNING: Keep the VM named `box` on Windows, to simplify your life!  Why?  As of 2026, Multipass requires that `/etc/hostname` (within any VM on Windows) never deviate from the original name of the VM ([#255](https://github.com/canonical/multipass/issues/255), [#3346](https://github.com/canonical/multipass/issues/3346)) — _otherwise the VM can never be rebooted!_**

   🍒 GURU TIPS 🍒

   If you need to create a 2nd IIAB VM on Windows, then set `iiab_hostname:` in the VM's [/etc/iiab/local_vars.yml](https://wiki.iiab.io/go/FAQ#What_is_local_vars.yml_and_how_do_I_customize_it%3F) before installing IIAB — to the exact same hostname originally set by Multipass.  RECAP: `/etc/hostname` MUST match the original Multipass name, before rebooting the VM!

   NOTE: Windows continues for years to [regularly damage](https://learn.microsoft.com/en-us/answers/questions/632301/hyper-v-default-switch-corrupts-hosts-ics-and-dns) its own networking file `C:\WINDOWS\System32\drivers\etc\hosts.ics` creating a related nightmare for Multipass.  To further troubleshoot VM networking on Windows, please see [Multipass's tips](https://documentation.ubuntu.com/multipass/en/latest/how-to-guides/troubleshoot/troubleshoot-networking/#troubleshoot-networking-on-windows).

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

   2) Click the **Download to IIAB** button on top, and paste in the URL of a short YouTube video (or URL of a very small YouTube channel/playlist).  2024-01-01 WARNING: Long videos and large channels/playlists do not yet work ([#79](https://github.com/iiab/calibre-web/issues/79)).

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

Finally, here are the older/manual steps for upgrading Calibre-Web, just for the record:

```
sudo -i
pipx reinstall library
cd /usr/local/calibre-web-py3
git pull https://github.com/iiab/calibre-web --no-rebase --no-edit
cd /opt/iiab/iiab
git pull https://github.com/iiab/iiab --no-rebase --no-edit
./runrole --reinstall calibre-web
```

In all cases, please [back up everything](https://github.com/iiab/iiab/tree/master/roles/calibre-web#back-up-everything) — to protect your books and videos/media as necessary!


### How do I test a pull request (PR) ?

1. Start with any Internet-in-a-Box where a very recent version of [IIAB Calibre-Web is already installed](#wrench-installation).
2. Let's say you want to test PR #96 (just as an example!) among other [pull requests](https://github.com/iiab/calibre-web/pulls).
3. Browse to the PR's website.  Example: https://github.com/iiab/calibre-web/pull/96
4. Right-click on the BLUE link on the RIGHT side, then click "Copy link address" (or similar).  Example:
![image](https://github.com/iiab/calibre-web/assets/2458907/c0b0a1aa-a1f0-4ed1-9374-1686d90c59b1)
5. Paste the URL into any blank document.  Example:
   ```
   https://github.com/deldesir/calibre-web/tree/deldesir-database
   ```
6. Remove `/tree/` from the middle of the URL.  _Replace those 6 characters with one single blank space._  Example:
   ```
   https://github.com/deldesir/calibre-web deldesir-database
   ```
7. Copy your own results from STEP 6 (both parts, including the space in the middle!) so that you're ready to paste this, as part of STEP 9 below.
8. Shell into your IIAB (e.g. run `multipass shell box`).  Or use ssh if you prefer.
9. Run these 3 commands within your IIAB VM: (the **bold part** below is just an example... _paste in your own results from STEP 6 above, INSTEAD OF THE 
BOLD PART!_)

   > cd /usr/local/calibre-web-py3<br>
sudo git pull **https://github.com/deldesir/calibre-web deldesir-database** --no-rebase --no-edit<br>
sudo iiab-update -f<br>

   If the "git pull" command above requires an email address, go ahead and set **any** email address, e.g. run: `sudo git config --global user.email "albert@einstein.edu"`

   Finally, here are the older/manual steps, just for the record:

   > sudo -i<br>
cd /usr/local/calibre-web-py3<br>
git pull https://github.com/iiab/calibre-web --no-rebase --no-edit<br>
git pull **https://github.com/deldesir/calibre-web deldesir-database** --no-rebase --no-edit<br>
cd /opt/iiab/iiab<br>
git pull https://github.com/iiab/iiab --no-rebase --no-edit<br>
./runrole --reinstall calibre-web &nbsp; &nbsp; &nbsp; &#35; Though `systemctl restart calibre-web` is sometimes enough!


### Can I transplant an old Calibre-Web and its content, to a new IIAB?

The safest approach is to transplant the older Calibre-Web and all of your content _together._

WARNING: Do not upgrade Calibre-Web!

1. Install the latest IIAB Calibre-Web onto your NEW IIAB.  (Ironically, it won't actually be used.  Most crucially, this installs xklb and yt-dlp.)  Then:
   1. Run `sudo systemctl stop calibre-web`
   2. Run `sudo mv /library/calibre-web /library/calibre-web.bkp`
2. On your OLD IIAB, run `sudo systemctl stop calibre-web`
   1. Copy the older `/library/calibre-web` (including all of its contents) to your NEW IIAB, ideally using `rsync -av` to carefully preserve all permissions etc.
3. Reboot your NEW IIAB, and try it!


## Troubleshooting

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
- `/var/log/xklb.log`
- Run `journalctl -u calibre-web`
- See also Calibre-Web's `-o <logfile>` command-line option, that's officially part of Calibre-Web [0.6.21+](https://github.com/janeczku/calibre-web/releases/tag/0.6.21) since 2023-10-21
- See also [Calibre-Web's logging documention](https://github.com/janeczku/calibre-web/wiki/Configuration#logfile-configuration) as mentioned within [github.com/iiab/iiab/tree/master/roles/calibre-web#backend](https://github.com/iiab/iiab/tree/master/roles/calibre-web#backend)
  1. To change Calibre-Web logging, log in to Calibre-Web (e.g. http://box.lan/books) then click **Admin** (by Tasks button, on top) **> Configuration / Edit Basic Configuration > Logfile Configuration**
  2. Then change these 2 settings:
     1. Log Level: `DEBUG`
     2. Location and name of logfile: `/var/log/calibre-web.log`


### What /tmp folders are used?

- `/library/downloads/calibre-web/` e.g. to download larger items like videos, before moving them into /library/calibre-web/* — 2026 CLARIFICATION: Calibre-Web [uploads to the temp folder](https://github.com/search?q=repo%3Aiiab%2Fcalibre-web+upload&type=code) so we set the temp folder for the process to be one on disk ([PR #4417](https://github.com/iiab/iiab/pull/4417)) rather than tmpfs.

- In the past, `/tmp/calibre_web/` was used for covers/thumbnails, and possibly also eBooks like test.pdf or test.epub etc, using hash-like filenames [e.g. random-sequences of characters] initially.


### Known Issues

Please if you possibly can, help us work on these important [known issues](https://github.com/iiab/calibre-web/issues) !