# IIAB Calibre-Web

_**Build your own "YouTube/Vimeo[*] Learning Library" using Internet-in-a-Box!**_

[Calibre-Web](https://github.com/iiab/iiab/blob/master/roles/calibre-web/README.rst#calibre-web-readme) (initial release 2015) is an open-source, web-based eBook server based on the popular [Calibre](https://calibre-ebook.com/) eBook management tool (initial release 2006). It provides a user-friendly interface for organizing, converting, reading and listening to e-books.

Starting in 2023/2024, Calibre-Web is being modified for [Internet-in-a-Box (IIAB)](https://internet-in-a-box.org/) to not only allow eBooks' collection and organization, but also the learning videos, audiocasts and images. This fork called [IIAB Calibre-Web](https://github.com/iiab/calibre-web) aims to help educators and communities to download the videos and audio recordings they truly need, from [almost 2000 websites](https://github.com/yt-dlp/yt-dlp/blob/master/supportedsites.md).

1. **[Getting Started](#1-getting-started)**
   - [Navigating the Interface](#navigating-the-interface)

2. **[Media Management](#2-media-management)**
   - [Uploading Media](#uploading-media)
     - [Supported Formats](#supported-formats)
     - [Uploading Process](#uploading-process)
   - [Downloading Media](#downloading-media)
     - [Supported Platforms and URLs](#supported-platforms-and-urls)
     - [Tweaking Video Quality](#tweaking-video-quality)
     - [Download Process and Steps](#download-process-and-steps)

3. **[Metadata Management](#3-metadata-management)**
   - [Metadata Extraction and Preservation](#metadata-extraction-and-preservation)
   - [Editing Metadata](#editing-metadata)
   - [Metadata Handling](#metadata-handling)

4. **[User Guide](#4-user-guide)**
   - [Managing Collections and Bookshelves](#managing-collections-and-bookshelves)
   - [Searching and Browsing Media](#searching-and-browsing-media)
   - [Customizing Preferences](#customizing-preferences)

5. **[Installation and Setup](#5-installation-and-setup)**
   - [System Requirements](#system-requirements)
   - [Installation Steps](#installation-steps)
     - [Monitoring Installation](#monitoring-installation)
   - [Post-Installation Configuration](#post-installation-configuration)
   - [Configuration Options](#configuration-options)
   - [Upgrading IIAB Calibre-Web](#upgrading-iiab-calibre-web)

6. **[Troubleshooting and Known Issues](#6-troubleshooting-and-known-issues)**
   - [Common Issues and Solutions](#common-issues-and-solutions)
   - [Known Issues and Workarounds](#known-issues-and-workarounds)
   - [How to Check Logs](#how-to-check-logs)
   - [IIAB Directories Used](#iiab-directories-used)
   - [System Requirements and Compatibility](#system-requirements-and-compatibility)
   - [FAQ](#faq)

7. **[Community and Feedback](#7-community-and-feedback)**
    - [Providing Feedback](#providing-feedback)
    - [Contributing to IIAB Calibre-Web](#contributing-to-iiab-calibre-web)

8. **[Developer Guide](#8-developer-guide)**
   - [Codebase Overview](#codebase-overview)
   - [Endpoints Documentation](#endpoints-documentation)
   - [Backend Development Tips](#backend-development-tips)
   - [Backend Components and Integrations](#backend-components-and-integrations)
   - [xklb and yt-dlp Integration](#xklb-and-yt-dlp-integration)
   - [Database Schema](#database-schema)

9. **[Resources](#9-resources)**
    - [Additional Documentation](#additional-documentation)
    - [Tutorials and Guides](#tutorials-and-guides)
    - [External Links and References](#external-links-and-references)


---

## 1. Getting Started

### Navigating the Interface

1. **Access the Web Interface**  
   Open a web browser and navigate to:  
   ```
   http://<VM-IP-Address>/books
   ```
   Replace `<VM-IP-Address>` with your VM’s actual IP address (from `multipass list` or `hostname -I`).

2. **Log In**  
   - Username: `Admin`  
   - Password: `changeme`  

3. **Download a Video**  
   - Paste a YouTube video URL (or small playlist/channel) using the **Download to IIAB** button.
   - Monitor progress using the **Tasks** button.

4. **Explore Media**  
   - Click **Internet in a Box** to view and organize downloaded videos, books, and other media.

---

## 2. Media Management

Effectively managing your digital media (ebooks, videos...) is at the core of IIAB Calibre-Web, and adding them either via uploading or downloading (from an online platform) is straightforward, with support for various formats.

#### Supported Formats
IIAB Calibre-Web accommodates common formats for each media type, such as EPUB, PDF, MP4, MP3, JPEG, and PNG, ensuring seamless integration into your library.

#### Uploading Process
1. Navigate to the **Upload Media** section.
2. Select the desired file(s) or drag and drop them into the upload area.
3. Assign relevant metadata or edit existing details before confirming the upload.
4. Review the uploaded media in your library.

### Downloading Media

Leverage IIAB Calibre-Web's robust downloading capabilities to fetch media from supported platforms.

#### Supported Platforms and URLs
Download videos, audiobooks, or other media from platforms like YouTube, Vimeo, or publicly available URLs, ensuring compatibility with multiple sources.

#### Tweaking Video Quality
<!-- TODO: enable adjustments of video quality settings, resolution, and formats before the download process to optimize storage usage or viewing preferences. Currently this is done in constants.py -->

#### Download Process and Steps
1. Enter the URL of the desired video via the **Download to IIAB** button.
<!-- 2. Select download preferences, such as quality, format. -->
2. Monitor the download progress in **Tasks** page and review the item once complete.

---

## 5. Installation and Setup

As of November 2024, the Multipass virtual machine (VM) system is the easiest way to install IIAB Calibre-Web. Before you dive in the installation process, ensure the following system requirements are met:

### System Requirements
- **Operating System**: Linux, Windows 10+ (Pro preferred), or macOS
- **Hardware**: A computer with at least **8 GB RAM**
- **Multipass**: Version **1.14.1+** is required. Ensure your version is up-to-date by running:
  ```bash
  multipass version
  ```
  > ⚠️ **Note for Windows Users**: Windows Home requires VirtualBox for Multipass. Ensure **hardware virtualization** (e.g., Intel VT-x or AMD-V) is enabled in your BIOS. Follow [this guide](https://youtu.be/Bo5IqUXvyxQ?t=72) for enabling virtualization.

### Installation Steps

1. **Install Multipass**  
   Download and install **Multipass 1.14.1+** from [multipass.run](https://multipass.run/install).

   - On Windows or macOS: Ensure your system is fully updated before installation.
   - On Linux: Verify compatibility and install via the official package manager.

2. **Prepare the Configuration File**  
   - On Linux, download the configuration file by running:
     ```bash
     curl https://raw.githubusercontent.com/iiab/calibre-web/master/scripts/omg.yml > omg.yml
     ```
   - On Windows or macOS, manually create a file named `omg.yml` and copy/paste the content from [this link](https://raw.githubusercontent.com/iiab/calibre-web/master/scripts/omg.yml).

3. **Launch the Multipass VM**  
   - For Linux, run:
     ```bash
     multipass launch 25.04 -c 2 -m 2G -d 20G -n box --cloud-init omg.yml
     ```
   - For Windows/macOS, use:
     ```bash
     multipass launch -c 2 -m 2G -d 20G -n box --cloud-init omg.yml
     ```
     > 🍒 **Tip for Windows Users**: Keep the VM named `box` to avoid potential issues. Changing the hostname can break VM reboots ([details here](https://github.com/canonical/multipass/issues/3346)).

4. **Verify the VM's IP Address**  
   After a few minutes, check your VM's IP address by running:
   ```bash
   multipass list
   ```
   > ⚠️ **Note**: On Windows, avoid using the top-most IP address in the list after rebooting your VM—it may be stale.


### Monitoring Installation

Once the Multipass VM is running, installation of IIAB Calibre-Web will begin automatically.

1. Log into the VM in another terminal window:
   ```bash
   multipass shell box
   ```
2. Monitor installation progress:
   ```bash
   sudo tail -f /var/log/cloud-init-output.log
   ```
   Installation typically takes **2 to 20 minutes**. Look for the completion message:  
   _"INTERNET-IN-A-BOX (IIAB) SOFTWARE INSTALL IS COMPLETE."_  

> 🍒 **Optional Debugging Commands**  
   If you're curious about additional ways to monitor installation, try the following:
   ```bash
   sudo -i  # Switch to root
   pgrep iiab -a
   tail -f /opt/iiab/iiab/iiab-install.log
   ```

### Upgrading IIAB Calibre-Web

If you already have a recent version of IIAB Calibre-Web, upgrading is simple:

1. Update the software:
   ```bash
   sudo iiab-update -f
   ```
   > If your VM is named `box`, you can automate this from your host machine:
   ```bash
   multipass exec box -- sudo iiab-update -f
   ```

2. For comprehensive updates, including OS and Ansible:
   ```bash
   sudo iiab-update
   ```
   > Again, this can be automated from your host machine using:
   ```bash
   multipass exec box sudo iiab-update && multipass restart box
   ```



