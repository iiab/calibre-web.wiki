Calibre-web is an exceptional tool based on Calibre for organizing, converting and reading e-books. This wiki is about a modified version of Calibre-web that lets you not only manage your digital books, but also enjoy your favorite videos and images, all from an intuitive interface.

This wiki is designed to guide you through the new features we added and help you get the most out of this enhanced version. You'll find detailed instructions on how to install and use the new features, how to configure them to suit your preferences, and answers to frequently asked questions.

### Added features

Calibre-web already offers the possibility of downloading different file formats, which can be configured via the "Enable downloads" option under "Admin > Basic Configuration > Feature Configuration". You can specify which file formats are allowed in the "Allowed Allowed Uploaded Fileformats" section.

#### Supported media formats

In addition to the file formats traditionally associated with e-books, we extends Calibre-web capabilities by adding support for certain video and image formats. The aim is to enable users to manage not only their e-books, but also their media, while ensuring a smooth reading experience directly in their browser.

Below is a list of the media formats we've been working on to ensure full support, including upload, playback and display of associated covers:

**Video formats:**

| Video format | Upload | Playback | Cover
|--------------|--------|----------|------
MP4 | Supported | Supported | Supported
WEBM | Supported | Supported | Supported
AVI | Not yet tested | Not yet tested | Not yet tested
MKV | Not yet tested | Not yet tested | Not yet tested
M4V | Not yet tested | Not yet tested | Not yet tested
MPG | Not yet tested | Not yet tested | Not yet tested
MPEG | Not yet tested | Not yet tested | Not yet tested
OGV | Not yet tested | Not yet tested | Not yet tested
... | ... | ... | ...

**Image formats:**

| Image format | Upload | Display | Cover
|--------------|--------|----------|------
JPG | Supported | Supported | Supported
JPEG | Supported | Supported | Supported
PNG | Supported | Not yet supported | Not yet supported
GIF | Not yet tested | Not yet tested | Not yet tested
MPEG | Not yet tested | Not yet tested | Not yet tested
SVG | Not yet tested | Not yet tested | Not yet tested
MPEG | Not yet tested | Not yet tested | Not yet tested
WEBP | Not yet tested | Not yet tested | Not yet tested
MPEG | Not yet tested | Not yet tested | Not yet tested

NB. For videos, an image extracted from the video using the FFmpeg library is used as the cover, while for images, the image itself is used as the cover.

#### Download online media

