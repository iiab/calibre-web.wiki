# IIAB Calibre-Web

_**Build your own "YouTube/Vimeo[*] Learning Library" using Internet-in-a-Box!**_

[Calibre-Web](https://github.com/iiab/iiab/blob/master/roles/calibre-web/README.rst#calibre-web-readme) (initial release 2015) is an open-source, web-based eBook server based on the popular [Calibre](https://calibre-ebook.com/) eBook management tool (initial release 2006). It provides a user-friendly interface for organizing, converting, reading and listening to e-books.

Starting in 2023/2024, Calibre-Web is being modified for [Internet-in-a-Box (IIAB)](https://internet-in-a-box.org/) to not only allow eBooks' collection and organization, but also the learning videos, audiocasts and images. This fork called [IIAB Calibre-Web](https://github.com/iiab/calibre-web) aims to help educators and communities to download the videos and audio recordings they truly need, from [almost 2000 websites](https://github.com/yt-dlp/yt-dlp/blob/master/supportedsites.md).

1. **[Getting Started](https://github.com/iiab/calibre-web/wiki/1.-Getting-Started)** ✅❌❌
   - [Accessing IIAB Calibre-Web](https://github.com/iiab/calibre-web/wiki/1.-Getting-Started#accessing-iiab-calibre-web) ✅✅❌
   - [Navigating the Interface](https://github.com/iiab/calibre-web/wiki/1.-Getting-Started#navigating-the-interface) ✅✅❌

2. **[Media Management](https://github.com/iiab/calibre-web/wiki/2.-Media-Management)** ✅❌❌
   - [Uploading Media](https://github.com/iiab/calibre-web/wiki/2.-Media-Management#uploading-media) ✅❌❌
     - [Uploading Process](https://github.com/iiab/calibre-web/wiki/2.-Media-Management#uploading-process) ✅❌❌
   - [Downloading Media](https://github.com/iiab/calibre-web/wiki/2.-Media-Management#downloading-media) ✅❌❌
     - [Supported URLs](https://github.com/iiab/calibre-web/wiki/2.-Media-Management#supported-urls) ✅✅✅
     - [Tweaking Video Quality](https://github.com/iiab/calibre-web/wiki/2.-Media-Management#tweaking-video-quality) ✅❌❌
     - [Download Process and Steps](https://github.com/iiab/calibre-web/wiki/2.-Media-Management#download-process-and-steps) ✅✅✅

3. **[Metadata Management](https://github.com/iiab/calibre-web/wiki/3.-Metadata-Management)** ✅✅❌
   - [Metadata Extraction and Preservation](https://github.com/iiab/calibre-web/wiki/3.-Metadata-Management#metadata-extraction-and-preservation) ✅✅❌
   - [Editing Metadata](https://github.com/iiab/calibre-web/wiki/3.-Metadata-Management#editing-metadata) ✅✅❌
   - [Metadata Handling](https://github.com/iiab/calibre-web/wiki/3.-Metadata-Management#metadata-handling) ✅✅❌
   - [Cover Art Extraction](https://github.com/iiab/calibre-web/wiki/3.-Metadata-Management#cover-art-extraction) ✅✅❌

4. **[User Guide](#4-user-guide)** ❌❌❌
   - [Managing Collections and Bookshelves](#managing-collections-and-bookshelves) ❌❌❌
   - [Searching and Browsing Media](#searching-and-browsing-media) ❌❌❌
   - [Customizing Preferences](#customizing-preferences) ❌❌❌

5. **I[nstallation and Setup](https://github.com/iiab/calibre-web/wiki/5.-Installation-and-Setup)** ✅❌❌
   - [System Requirements](https://github.com/iiab/calibre-web/wiki/5.-Installation-and-Setup#system-requirements) ✅✅❌
   - [Installation Steps](https://github.com/iiab/calibre-web/wiki/5.-Installation-and-Setup#installation-steps) ✅✅❌
     - [Monitoring Installation](https://github.com/iiab/calibre-web/wiki/5.-Installation-and-Setup#monitoring-installation) ✅✅❌
   - [Post-Installation Configuration](#post-installation-configuration) ❌❌❌
   - [Configuration Options](#configuration-options) ✅❌❌
     - [Enable Uploads](#enable-uploads) ✅✅❌
   - [Upgrading IIAB Calibre-Web](#upgrading-iiab-calibre-web) ✅✅✅

6. **[Troubleshooting and Known Issues](#6-troubleshooting-and-known-issues)** ✅✅❌
   - [Common Issues and Solutions](#common-issues-and-solutions) ✅❌❌
   - [Known Issues and Workarounds](#known-issues-and-workarounds) ✅❌❌
   - [How to Check Logs](#how-to-check-logs) ✅✅❌
   - [IIAB Directories Used](#iiab-directories-used) ✅✅❌
   - [FAQ](#faq) ✅✅❌

7. **[Community and Feedback](#7-community-and-feedback)** ❌❌❌
    - [Providing Feedback](#providing-feedback) ❌❌❌
    - [Contributing to IIAB Calibre-Web](#contributing-to-iiab-calibre-web) ❌❌❌

8. **[Developer Guide](#8-developer-guide)** ❌❌❌
   - [Codebase Overview](#codebase-overview) ❌❌❌
   - [Endpoints Documentation](#endpoints-documentation) ❌❌❌
   - [Backend Development Tips](#backend-development-tips) ❌❌❌
   - [Backend Components and Integrations](#backend-components-and-integrations) ❌❌❌
   - [xklb and yt-dlp Integration](#xklb-and-yt-dlp-integration) ❌❌❌
   - [Database Schema](#database-schema) ❌❌❌

9. **[Resources](#9-resources)** ❌❌❌
    - [Additional Documentation](#additional-documentation) ❌❌❌
    - [Tutorials and Guides](#tutorials-and-guides) ❌❌❌
    - [External Links and References](#external-links-and-references) ❌❌❌

<!-- @holta or @avni, Feel free to adjust the status of any sections as needed!
First status: Is is it clickable / does the link work
Second status: Does it have some text?
Third status: Is the text relevant? Is it reviewed?
No status: Ready for production
-->
