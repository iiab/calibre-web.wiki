_**Build your own "YouTube/Vimeo[*] Learning Library" using Internet-in-a-Box!**_

[Calibre-Web](https://github.com/iiab/iiab/blob/master/roles/calibre-web/README.rst#calibre-web-readme) (initial release 2015) is an open-source, web-based eBook server based on the popular [Calibre](https://calibre-ebook.com/) eBook management tool (initial release 2006). It provides a user-friendly interface for organizing, converting, reading and listening to e-books.

Starting in 2023/2024, Calibre-Web is being modified for [Internet-in-a-Box (IIAB)](https://internet-in-a-box.org/) to not only allow eBooks' collection and organization, but also the learning videos, audiocasts and images. This fork called [IIAB Calibre-Web](https://github.com/iiab/calibre-web) aims to help educators and communities to download the videos and audio recordings they truly need, from [almost 2000 websites](https://github.com/yt-dlp/yt-dlp/blob/master/supportedsites.md).

1. **[Getting Started](#1-getting-started)**
   - [Navigating the Interface](#navigating-the-interface)

2. **Media Management**
   - Supported Media Types
     - E-books and Audiobooks
     - Videos and Images
     - Cover Art Handling
   - Uploading Media
     - Supported Formats
     - Uploading Process
   - Downloading Media
     - Supported Platforms and URLs
     - Tweaking Video Quality
     - Download Process and Steps

3. **Metadata Management**
   - Metadata Extraction and Preservation
   - Editing Metadata
   - Metadata Handling

4. **User Guide**
   - Managing Collections and Bookshelves
   - Searching and Browsing Media
   - Customizing Preferences

5. **[Installation and Setup](#5-installation-and-setup)**
   - [System Requirements](#system-requirements)
   - [Installation Steps](#installation-steps)
     - [Monitoring Installation](#monitoring-installation)
   - Post-Installation Configuration
   - Configuration Options
   - [Upgrading IIAB Calibre-Web](#upgrading-iiab-calibre-web)

6. **Troubleshooting and Known Issues**
   - Common Issues and Solutions
   - Known Issues and Workarounds
   - How to Check Logs
   - IIAB Directories Used
   - System Requirements and Compatibility
   - FAQ

7. **Community and Feedback**
    - Providing Feedback
    - Contributing to IIAB Calibre-Web

8. **Developer Guide**
   - Codebase Overview
   - Endpoints Documentation
   - Backend Development Tips
   - Backend Components and Integrations
   - xklb and yt-dlp Integration
   - Database Schema

9. **Resources**
    - Additional Documentation
    - Tutorials and Guides
    - External Links and References

---

## Navigating the Interface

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

## 5. Installation and Setup

As of November 2024, the Multipass virtual machine (VM) system is the easiest way to install IIAB Calibre-Web. Before you dive in the installation process, ensure the following system requirements are met:

### System Requirements
- **Operating System**: Linux, Windows 10+ (Pro preferred), or macOS
- **Hardware**: A computer with at least **8 GB RAM**
- **Multipass**: Version **1.14.1+** is required. Ensure your version is up-to-date by running:
  ```bash
  multipass version
  ```
  > ⚠️ **Note for Windows Users**: Windows Home requires VirtualBox for Multipass. Ensure **hardware virtualization** (e.g., Intel VT-x or AMD-V) is enabled in your BIOS. Follow [[this guide](https://youtu.be/Bo5IqUXvyxQ?t=72)](https://youtu.be/Bo5IqUXvyxQ?t=72) for enabling virtualization.

### Installation Steps

1. **Install Multipass**  
   Download and install **Multipass 1.14.1+** from [[multipass.run](https://multipass.run/install)](https://multipass.run/install).

   - On Windows or macOS: Ensure your system is fully updated before installation.
   - On Linux: Verify compatibility and install via the official package manager.

2. **Prepare the Configuration File**  
   - On Linux, download the configuration file by running:
     ```bash
     curl https://raw.githubusercontent.com/iiab/calibre-web/master/scripts/omg.yml > omg.yml
     ```
   - On Windows or macOS, manually create a file named `omg.yml` and copy/paste the content from [[this link](https://raw.githubusercontent.com/iiab/calibre-web/master/scripts/omg.yml)](https://raw.githubusercontent.com/iiab/calibre-web/master/scripts/omg.yml).

3. **Launch the Multipass VM**  
   - For Linux, run:
     ```bash
     multipass launch 25.04 -c 2 -m 2G -d 20G -n box --cloud-init omg.yml
     ```
   - For Windows/macOS, use:
     ```bash
     multipass launch -c 2 -m 2G -d 20G -n box --cloud-init omg.yml
     ```
     > 🍒 **Tip for Windows Users**: Keep the VM named `box` to avoid potential issues. Changing the hostname can break VM reboots ([[details here](https://github.com/canonical/multipass/issues/3346)](https://github.com/canonical/multipass/issues/3346)).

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
   multipass exec box sudo iiab-update && multipass restart box
   ```



