# TJC GG Service Flow

Automates service preparation on [service.tjc.org](https://service.tjc.org) and lower thirds on [H2R Graphics](https://h2r.graphics/) from Google Sheets.

## Overview

This repository contains a unified Chrome Extension designed to streamline the weekly service workflow for True Jesus Church.

The extension integrates the previously standalone `tjc-automator` and `h2r-controller` into a single, seamless tool:
- **Service.tjc.org Autofill**: Sequential autofilling of sermon details, speakers, and hymns directly from Google Sheets via an interactive floating sidebar.
- **H2R Graphics Integration**: A one-click workflow that takes the autofilled sermon data and pushes it to an H2R Graphics lower third on your local network.
- **Live Background Verse Sync**: A background observer that listens for Bible verses pushed to `service.tjc.org` and seamlessly relays them to an H2R Graphics instance.

## Installation & Setup

### Loading the Extension in Chrome
1. Open Google Chrome and navigate to `chrome://extensions/`.
2. Enable **Developer mode** using the toggle switch in the top-right corner.
3. Click **Load unpacked** and select the root directory of this repository (`tjcgg-service-flow`).

### Initialization for First Use
1. Map the fields in 'service.tjc.org' by clicking on the 'Map' icon and then clicking on the respective field that needs to be filled in.  For example, click on the Map icon for Sermon Title ZH in the extension, then click on the Sermon Title ZH field on service.tjc.org.  Map all of the fields before use
2. Install H2R Graphics
3. Create the Lower Third element in H2R and click on Edit > API > Copy Update URI.  Paste the URI into the H2R 'Update URL' field
4. Enter the IP address of the computer where H2R Graphics is installed.  If it's installed on the same computer, address would be http://localhost:4001.  If it's installed on another computer, please ensure it is on the same network.
5. Enter the project ID from H2R Graphics.  The most common default is ABCD
6. Enter the Lower Third Graphic ID.  This is the last part of the URL from the Update URL
7. If you are using the Bible Verse graphics for H2R, create a Messages element in H2R and enter the graphic ID in the Settings tab of the extension.  The IP address and project ID will also need to be filled in and will be the same as the Lower Third graphics value.

## Usage
1. Pin the extension and ensure it is active when navigating to `service.tjc.org`.
2. Open the floating sidebar (the blue wand icon) on `service.tjc.org`.
3. In the **Schedule** tab, paste your Google Sheet URL and click **Load Schedule Data**.
4. Select the service you wish to prepare.
5. Click **Auto-Fill & Push to H2R** to automatically fill the web form and push the corresponding graphic payload to your H2R Graphics server.

*Note: You can configure the IP address, Port, and specific JSON Payload mappings for H2R Graphics under the **Settings** tab.*
