[Calibre-Web](https://github.com/iiab/iiab/blob/master/roles/calibre-web/README.rst#calibre-web-readme) (initial release 2015) is an exceptional tool based on [Calibre](https://calibre-ebook.com/) (initial release 2006) for organizing, converting, reading and listening to e-books.  This is being modified for [Internet-in-a-Box](https://internet-in-a-box.org/) to not only allow you to manage your digital books — but also your favorite videos, audiocasts and images — all from an intuitive interface.

<!-- This wiki is designed to guide you through the new features we added and help you get the most out of this enhanced version. You'll find detailed instructions on how to install and use the new features, how to configure them to suit your preferences, and answers to frequently asked questions. -->

### E-books & Audiobooks...

Administrators can customize which Calibre-Web file formats are allowed after logging in, under **Admin > Edit Basic Configuration > Feature Configuration** — by adding or removing file formats in the **Allowed Upload Fileformats** section.

🍒 GURU TIP 🍒

The **Enable uploads** checkbox should already be set, for the Admin account (e.g. teachers!)  But feel free to also enable uploads/downloads on a per-user basis, e.g. if a student co-librarian is helping everyone manage the collection?  (N.B. This checkbox might possibly be renamed to **Enable uploads & downloads** in future.)

### ...plus Videos & Images

In addition to e-book and audiobook file formats, Internet-in-a-Box extends Calibre-Web capabilities by adding support for common video and image formats. The aim is to help you organize learning videos, illustrations and photos — rather than just traditional books.  <!-- the file formats traditionally associated with... manage their media, ensuring a smooth reading experience directly in their browser. -->

Below is a list of the media formats (proposed in [EXTENSIONS_AUDIO, EXTENSIONS_VIDEO, EXTENSIONS_IMAGE](https://github.com/iiab/calibre-web/blob/deldesir-media-upload/cps/constants.py#L145-L147)) we've been working on to ensure full support, including upload, playback and display of associated covers a.k.a. thumbnails:

**Video formats:**

| Video format | Upload | Playback | Cover
|--------------|--------|----------|------
MP4 | Supported | Supported | Supported
WEBM | Supported | Supported | Supported
AVI | Not yet tested | Not yet tested | Not yet tested
MKV | Not supported | Not supported | Not supported
M4V | Not yet tested | Not yet tested | Not yet tested
MPG | Not yet tested | Not yet tested | Not yet tested
MPEG | Not yet tested | Not yet tested | Not yet tested
OGV | Not yet tested | Not yet tested | Not yet tested
... | ... | ... | ...
Some video formats (MKV...) will not be able to play via the browser due to lack of native support or missing codecs. This is up to the user to circumvent this issue using plugins.

We recommend and prefer MP4 or WebM, as these can be played without hassle in most all browsers.

**Image formats:**

| Image format | Upload | Display | Cover
|--------------|--------|----------|------
JPG | Supported | Supported | Supported
JPEG | Supported | Supported | Supported
PNG | Supported | Not yet supported | Not yet supported
GIF | Not yet tested | Not yet tested | Not yet tested
MPEG | Not yet tested | Not yet tested | Not yet tested
[SVG](https://github.com/openzim/python-scraperlib/issues/113) | Not yet tested | Not yet tested | Not yet tested
MPEG | Not yet tested | Not yet tested | Not yet tested
WEBP | Not yet tested | Not yet tested | Not yet tested
MPEG | Not yet tested | Not yet tested | Not yet tested

**Audio Formats:**

[Provide link/context for audiobook/podcast/music norms at minimum, mentioning those [removing {ogg,wav} support for MP3](https://github.com/canonical/lxd/pull/12383) ?]

**eBook Formats:**

[Provide link/context around modern & evolving norms!]

N.B. For videos, an image extracted from the video using the FFmpeg library is used as the cover — while for images, the image itself is used as the cover. 

#### Download Online Media

For the moment, we only support YouTube.  A button for downloading videos is displayed if the user's role allows it.  The need is for something like [calibredb](https://manual.calibre-ebook.com/generated/en/calibredb.html) to import videos and their metadata.

Important metadata associated with every downloaded video/playlist/channel should be retained automatically, for teachers/students and all.

The challenge is not so much downloading of video(s) themselves, but rather how to store associated metadata in (or alongside) Calibre-Web's metadata.db database.  At first glance, the [xklb](https://github.com/chapmanjacobd/library/) command-line application seems a great candidate ([usage](https://github.com/chapmanjacobd/library/blob/main/xklb/lb.py#L47-L126)) to enable ETL-like integration / translation as follows:

- Copy tables between xklb and Calibre-Web databases: simply <!-- define an interface to --> convert xklb tables to Calibre-Web tables.

- Update or supplement `/library/calibre-web/metadata.db` with critical missing table(s) / field(s) like duration, size, views...

- Build upon [xklb's merge feature](https://github.com/chapmanjacobd/library/blob/main/xklb/scripts/merge_dbs.py) for (ad-hoc?) import of video/playlist/channel metadata.

### xklb and yt-dlp Back-end Integration

In a dev branch for now:

- Support online video download: [PR deldesir/calibre-web#27](https://github.com/deldesir/calibre-web/pull/27)
- Fix url validation and author name: [PR deldesir/calibre-web#28](https://github.com/deldesir/calibre-web/pull/28)

[xklb](https://github.com/chapmanjacobd/library) needs to be installed for things like PR #27 above — as a back-end to handle videos / media from YouTube etc:

`sudo pipx install xklb`

If you later upgrade xklb, make sure that its internal dependencies like yt-dlp (yt_dlp with an underscore, in Python contexts) are also upgraded:

`sudo pipx upgrade --include-injected xklb`

(Whereas `sudo pipx upgrade xklb && sudo pipx reinstall xklb` also works, but is slower and inefficient.)

Finally, you can verify that yt-dlp was upgraded to the [latest release](https://github.com/yt-dlp/yt-dlp/releases):

`sudo /root/.local/pipx/venvs/xklb/bin/yt-dlp --version`

This should correspond to the yt-dlp version specified by xklb's [pdm.lock around lines 2620-2636](https://github.com/chapmanjacobd/library/blob/main/pdm.lock#L2620-L2636) (e.g. yt-dlp version `2013.10.13` as of [2023-10-24](https://github.com/chapmanjacobd/library/blob/5e75c19ea998d2e7c105491a0b2657a98be3b6d6/pdm.lock#L2620-L2636)).

### How do I check logs?

For now:

- `/var/log/calibre-log`
- `/var/log/yb.log`
- Run `journalctl -u calibre-web`
- See also Calibre-Web's `-o <logfile>` command-line option, that's officially part of Calibre-Web [0.6.21+](https://github.com/janeczku/calibre-web/releases/tag/0.6.21) since 2023-10-21
- See also [Calibre-Web's logging documention](https://github.com/janeczku/calibre-web/wiki/Configuration#logfile-configuration) as mentioned within https://github.com/iiab/iiab/tree/master/roles/calibre-web#backend

### What /tmp folders are used?

For now:

- `/tmp/calibre_web/` e.g. for covers/thumbnails, and possibly also eBooks like test.pdf or test.epub etc, using hash-like filenames [e.g. random-sequence of characters] initially?
- `/library/downloads/calibre-web/` e.g. to download larger items like videos, before moving them into /library/calibre-web/*

### Install

Install instructions are not quite ready as of 2023-10-26, but will appear soon.  An outline is here: https://github.com/deldesir/calibre-web/pull/12#issuecomment-1648625517